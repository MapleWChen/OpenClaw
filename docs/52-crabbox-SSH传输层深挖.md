---
title: Crabbox SSH传输层深挖
summary: Crabbox SSH传输层核心实现：三重重试机制、ControlMaster复用、WSL2特殊处理、Windows rsync、就绪等待、安全边界
type: 方案
status: 有效
updated: 2026-08-29
---

# Crabbox SSH传输层深挖

`internal/cli/ssh.go`（2752 行）是 Crabbox 的 SSH 传输基础设施，为所有远程操作提供统一、弹性、安全的通道。核心设计：**三重重试**（端口 fallback → transport retry → mux failure fallback）、**智能复用**（ControlMaster multiplexing）、**平台适配**（Windows/WSL2 特殊处理）、**安全边界**（环境变量过滤/主机密钥验证）。

---

## 1. SSHTarget 模型

`SSHTarget` 是远程目标的完整描述，贯穿整个 CLI：

```go
type SSHTarget struct {
    User, Host, Port, FallbackPorts string
    Key, CertificateFile, KnownHostsFile, HostKeyAlias, SSHHostKey string
    TargetOS, WindowsMode, ReadyCheck string
    AuthSecret, NoControlMaster, DisableHostKeyChecking, SSHConfigProxy bool
    NetworkKind NetworkMode
    ProxyCommand string
    ChildEnvDenylist, ChildEnv map[string]string
}
```

关键字段：
- **FallbackPorts**：备用端口列表（如 `["22", "2222"]`），支持多端口探测
- **AuthSecret**：标记使用密钥文件（非 agent），触发 `NoControlMaster`
- **SSHConfigProxy**：通过 SSH ProxyCommand 连接
- **ChildEnvDenylist**：禁止传递到子进程的环境变量（如桌面密码）
- **WindowsMode**：`normal` / `wsl2` / `native`，决定远程命令包装方式

---

## 2. SSH 连接建立：三重重试

### 2.1 端口级 Fallback

`waitForSSHReady` / `runSSHQuietWithOptionsResolvePort` 等函数对 `sshPortCandidates(target.Port, target.FallbackPorts)` 中的每个端口依次尝试：

1. **TCP dial**（5秒超时）→ 检测端口是否开放
2. **SSH transport probe**（`sshTransportProbeCommand` = `exit 0`）→ 检测 SSH 服务是否可达
3. **SSH ready check**（`sshReadyCommand`）→ 检测远程环境是否就绪

```
端口探测顺序：
  configured port → fallback port 1 → fallback port 2 → ...
  每级：TCP closed → TCP open + SSH auth fail → SSH ready
```

Windows 目标使用更宽松的 profile（`connectTimeout=10`, `connectionAttempts=3`）。

### 2.2 Transport 级重试

`sshTransportPreparation.run` 实现 transport 级重试：

```go
func (p *sshTransportPreparation) run(...) error {
    multiplexed := runtime.GOOS != "windows" && !target.AuthSecret && !target.NoControlMaster
    for attempt := 0; ; attempt++ {
        probe := target
        if attempt == 2 {
            probe.NoControlMaster = true  // 第3次禁用复用
        }
        muxFailure, err := p.runOnce(ctx, probe, ...)
        if err == nil || ctx.Err() != nil || exitCode(err) != 255 || !muxFailure || attempt == 2 {
            return err
        }
    }
}
```

- **最多 3 次**：前 2 次尝试复用 multiplexing，第 3 次强制 `NoControlMaster`
- **Mux failure 检测**：通过 `sshMuxFailureDetector` 捕获 `mux_client_request_session: send fds failed` 错误
- **退出码 255**：仅 SSH 连接错误才重试（其他错误直接返回）

### 2.3 Mux Failure Detector

```go
type sshMuxFailureDetector struct {
    log      []byte
    overflow bool
}
```

- 最多缓存 512 字节 SSH 错误输出
- 检测精确的两行错误模式：
  ```
  mm_send_fd: sendmsg(0): ...  （或 1/2）
  mux_client_request_session: send fds failed
  ```
- 溢出（>512字节）视为非 mux 错误，不触发 fallback

---

## 3. ControlMaster Multiplexing

### 3.1 自动启用条件

非 Windows + 非 AuthSecret + 非 NoControlMaster：

```go
if runtime.GOOS == "windows" {
    // Windows OpenSSH 不支持 Unix domain socket 复用
    args = append(args, "-o", "ControlMaster=no", ...)
} else if target.AuthSecret || target.NoControlMaster {
    args = append(args, "-o", "ControlMaster=no", ...)
} else {
    args = append(args,
        "-o", "ControlMaster=auto",
        "-o", "ControlPersist=10m",
        "-o", "ControlPath="+sshControlPath(target),
    )
}
```

### 3.2 ControlPath 生成

基于目标特征的 SHA1 哈希（前 4 字节）：

```go
scope := strings.Join([]string{
    target.User, target.Key, target.CertificateFile,
    target.KnownHostsFile, target.HostKeyAlias,
    strings.TrimSpace(target.SSHHostKey), target.ProxyCommand,
}, "\x00")
sum := sha1.Sum([]byte(scope))
// /tmp/crabbox-ssh-<4bytehex>-%C
```

同一目标自动复用连接，避免重复握手。

---

## 4. 主机密钥验证

### 4.1 三种模式

| 模式 | StrictHostKeyChecking | 实现 |
|------|----------------------|------|
| **禁用检查** | `no` | `UserKnownHostsFile=/dev/null`, `LogLevel=ERROR` |
| **接受新主机** | `accept-new` | 默认，首次自动接受 |
| **严格验证** | `yes` | 需提供 HostKeyAlias 或 SSHHostKey |

### 4.2 静态主机密钥

当 `SSHHostKey` 提供时：
- 禁用 `GlobalKnownHostsFile`、`KnownHostsCommand`、`VerifyHostKeyDNS`、`UpdateHostKeys`、`CheckHostIP`
- 设置 `HostKeyAlias` + `HostKeyAlgorithms`（自动选择 ed25519 或 RSA+SHA512/256）

---

## 5. 环境变量安全边界

### 5.1 ChildEnvDenylist

防止敏感环境变量（如桌面密码）传递到 SSH 子进程：

```go
func ApplyTargetChildEnvironmentBoundary(cfg Config, target *SSHTarget) {
    target.ChildEnvDenylist = appendUniqueStrings(target.ChildEnvDenylist,
        externalDesktopChildEnvDenylist(cfg, target.TargetOS)...)
}
```

`externalDesktopChildEnvDenylist` 会保留历史环境名称，即使配置切换也不会泄露。

### 5.2 applyTargetChildEnvironment

```go
func applyTargetChildEnvironment(cmd *exec.Cmd, target SSHTarget) {
    // 1. 过滤 denylist 中的环境变量
    env = childEnvironmentWithout(env, blocked...)
    // 2. 应用 target.ChildEnv 覆盖
    for name, value := range target.ChildEnv {
        env = append(env, name+"="+value)
    }
}
```

---

## 6. 流式输出与结果获取

### 6.1 核心入口

| 函数 | 用途 |
|------|------|
| `runSSHStreamResult` | 流式执行，返回 exit code |
| `runSSHOutput` | 捕获 stdout（ trimmed ） |
| `runSSHCombinedOutput` | 捕获 stdout+stderr 合并 |
| `runIdempotentSSHCombinedOutput` | 幂等执行（最多 2 次，SSH 255 错误重试） |
| `runSSHInput` | 带 stdin 输入 |

### 6.2 流式执行流程

```go
func runSSHStreamResult(ctx context.Context, target SSHTarget, remote string, stdout, stderr io.Writer) (code int, err error) {
    // 1. 准备 workspace owner remote（WSL2 stdin staging）
    prepared, err := prepareWorkspaceOwnerRemote(ctx, target, remote, nil)
    // 2. 构建 SSH transport
    transport, err := prepareSSHTransport(target, prepared, nil, nil, 0, false, 0)
    // 3. 多端口尝试
    for _, port := range sshPortCandidates(target.Port, target.FallbackPorts) {
        runErr := transport.run(ctx, probe, "10", "3", stdout, stderr)
        if runErr == nil { return 0, nil }
        if !shouldRetrySSHPort(runErr) { return lastCode, runErr }
    }
}
```

### 6.3 输入处理

- **直接输入**（`direct io.ReadSeeker`）：Seek 回 0 后通过 SSH stdin 发送
- **Replayable input**：`replayableSSHInput` 支持多次重置（用于重试）
- **WSL2 特殊处理**：通过 `wsl2StdinScriptCommandWithPayload` 生成 PowerShell 脚本，base64 编码后通过 stdin 传输

---

## 7. Windows 特殊处理

### 7.1 远程命令包装

Windows Native 目标自动包装为 PowerShell：

```go
func wrapRemoteForTargetWithWaitTimeout(target SSHTarget, remote string, waitTimeout time.Duration) string {
    if isWindowsNativeTarget(target) {
        return powershellCommand(remote)  // base64 编码的 PowerShell
    }
    if isWindowsWSL2Target(target) {
        return wsl2CommandWithWaitTimeout(remote, waitTimeout)
    }
    return remote
}
```

### 7.2 WSL2 命令执行

通过 `wsl.exe --exec` 执行 bash 脚本，支持：
- **stdin 传输**：脚本+payload 通过 .NET `Console.OpenStandardInput()` 精确复制
- **超时控制**：`Stopwatch` + `WaitForExit(timeout)`，超时 kill 进程
- **清理保障**：`.crabbox-owned` 标记文件 + finally 块清理

### 7.3 Windows Rsync

优先使用 **WSL rsync**（需 `wsl.exe` + 原生 rsync/ssh）：
1. 复制 SSH key 到 WSL `/tmp/crabbox-wsl-*`（权限 600）
2. 转换路径：`C:\path` → `/mnt/c/path`
3. 执行 `wsl.exe rsync ...`

回退到 **Native rsync**（MSYS2）：
- 要求 `rsync.exe` 和 `ssh.exe` 在同一目录
- 设置环境变量 `MSYS2_ARG_CONV_EXCL=*`、`MSYS_NO_PATHCONV=1`
- 强制 `-e 'ssh'` 使用配对 ssh.exe

---

## 8. 远程命令构建

### 8.1 POSIX 命令

```bash
cd <workdir> && [. env files] && KEY=VALUE bash -lc '<command>'
```

- 支持多个 env file（`.crabbox/env/*`）
- 内联环境变量通过 `KEY='value'` 传递
- 使用 `bash -lc` 确保登录 shell 环境

### 8.2 Windows 命令

通过 PowerShell `-EncodedCommand`（UTF-16LE base64）执行：
- 设置 `$ProgressPreference = "SilentlyContinue"`
- 脚本写入临时文件后执行
- 确保 cleanup（Remove-Item）

---

## 9. Rsync 传输

### 9.1 核心参数

```go
args := []string{
    "-az",
    "-e", "ssh <sshBaseArgs>",
    "--files-from=-", "--from0",  // 使用 NUL 分隔文件列表
}
```

### 9.2 Workspace Owner Guard

非 Windows 目标在 rsync 前后启动 workspace owner 守护：

```go
// 开始前：启动远程守护进程
owner.rsyncPrepareCommand()
owner.rsyncGuardPayload(dst)
// 结束后：停止守护并验证无残留子进程
owner.rsyncStopCommand()
waitWorkspaceOwnerNoChild(rawGuardCtx, owner, 15*time.Second)
```

---

## 10. 安全设计

### 10.1 SSH 安全参数

```go
sshForwardingDenyArgs() []string{
    "-o", "ForwardAgent=no",
    "-o", "ForwardX11=no",
    "-o", "ForwardX11Trusted=no",
}
```

禁止 agent 转发和 X11 转发。

### 10.2 已知主机处理

- `StrictHostKeyChecking=accept-new`（默认）：自动接受新主机
- 提供 `SSHHostKey` 时启用严格模式 + 固定算法
- `KnownHostsFile` 默认为 `~/.ssh/known_hosts` 或 key 同目录下的 `known_hosts`

### 10.3 超时与保活

```go
"-o", "ConnectTimeout=10",
"-o", "ConnectionAttempts=3",
"-o", "ServerAliveInterval=15",
"-o", "ServerAliveCountMax=2",
```

- 连接超时 10 秒，最多 3 次尝试
- 每 15 秒发送保活包，最多 2 次无响应后断开

---

## 11. 架构总结

```
SSH 传输层（ssh.go 2752 行）
├── SSHTarget 模型
│   ├── 连接参数（User/Host/Port/FallbackPorts）
│   ├── 认证参数（Key/Certificate/HostKey）
│   └── 安全参数（ChildEnvDenylist/NoControlMaster/AuthSecret）
├── 三重重试
│   ├── 端口级：TCP dial → SSH transport probe → Ready check
│   ├── Transport 级：3 次尝试，第 3 次禁用 multiplexing
│   └── Mux failure：检测 fd 发送失败自动 fallback
├── ControlMaster 复用
│   ├── 自动启用（非 Windows + 非 AuthSecret）
│   ├── 10 分钟 persist
│   └── SHA1(scope) 路径哈希
├── 主机密钥验证
│   ├── Disabled（/dev/null）
│   ├── Accept-new（默认）
│   └── Strict（固定 HostKey + 算法）
├── 环境安全
│   ├── ChildEnvDenylist 过滤
│   └── ApplyTargetChildEnvironmentBoundary
├── 平台适配
│   ├── POSIX：bash -lc
│   ├── Windows Native：PowerShell -EncodedCommand
│   └── WSL2：wsl.exe --exec + stdin 精确复制
├── Rsync 传输
│   ├── 标准 rsync over SSH
│   ├── WSL rsync（优先）
│   └── Native rsync（MSYS2 fallback）
└── 远程命令构建
    ├── remoteCommandWithEnvFiles
    ├── remoteShellCommandWithEnvFiles
    └── remoteResetWorkdir / remoteGitSeed
```

---

## 12. 工程亮点

1. **三重弹性重试**：端口 → transport → mux fallback，最大化连接成功率
2. **智能复用**：ControlMaster 基于目标特征哈希，自动复用连接
3. **平台深度适配**：Windows/WSL2 特殊处理（PowerShell 编码、WSL stdin 脚本、rsync 路径转换）
4. **安全边界**：环境变量过滤、forwarding 禁用、主机密钥验证三层防护
5. **幂等性**：`runIdempotentSSHCombinedOutput` 支持关键操作自动重试
6. **可观测性**：详细的 wait progress 消息（端口状态/耗时/剩余时间）
