---
title: Crabbox核心命令架构与CoordinatorClient深挖
summary: Crabbox核心命令（run/warmup/prewarm）的完整执行流程、SSH远程执行架构（sshTransport/runSSHStreamResult）、CoordinatorClient通信协议（REST API + WebSocket），以及与OpenClaw主仓的集成机制。
type: 方案
status: 有效
updated: 2026-08-29
---

# Crabbox核心命令架构与CoordinatorClient深挖

## 1. 核心命令架构概览

### 1.1 命令执行流程

```
用户输入
  ↓
App.Run() → runKong()
  ↓
runCommandWithBenchmarkRecord()
  ↓
  ├─ DelegatedRunBackend.Run() → 无SSH，API委托
  └─ SSHLeaseBackend.Acquire() → 获取租约
        ↓
    同步（rsync/archive）
        ↓
    runSSHStreamResult() → SSH执行远程命令
        ↓
    流式输出（stdout/stderr MultiWriter）
        ↓
    产物收集（artifacts collect）
        ↓
    租约释放（ReleaseLease）
```

### 1.2 核心命令对比

| 命令 | 租约生命周期 | 同步 | 远程执行 | 产物收集 |
|------|-------------|------|----------|----------|
| `warmup` | 保留（--keep） | ❌ | ❌ | ❌ |
| `prewarm` | 保留 + Actions hydration | ✅ | ❌ | ❌ |
| `run` | 按需（--keep/--stop-after） | ✅ | ✅ | ✅ |

## 2. run命令深度解析

### 2.1 runCommandWithBenchmarkRecord（4249行run.go核心）

```go
func (a App) runCommandWithBenchmarkRecord(ctx context.Context, args []string, benchmarkCtx benchmarkRecordContext) (err error) {
    // 1. 解析flags（runFlags + leaseFlags）
    // 2. 加载配置（loadRunConfig）
    // 3. 扩展preset/scenario（expandRunProfile）
    // 4. 验证artifact globs
    // 5. 分支执行：
    //    a) DelegatedRunBackend → delegated.Run()
    //    b) SSHLeaseBackend → Acquire → Sync → SSH执行
}
```

### 2.2 两种执行路径

#### 2.2.1 DelegatedRun路径（Cloudflare/Lambda等）

```go
if delegated, ok := backend.(DelegatedRunBackend); ok {
    // 1. 验证routing
    validateDelegatedRunRouting(backend.Spec(), runReq, ...)
    
    // 2. 加载script（如需要）
    if scriptRequested && backend.Spec().Features.Has(FeatureModuleRun) {
        script, err = loadRunScript(*scriptPath, *scriptStdin, a.Stdin)
        runReq.Script = script
    }
    
    // 3. 执行
    result, runErr := delegated.Run(ctx, runReq)
    
    // 4. 后处理：proof、receipt、timing
    if runErr == nil && strings.TrimSpace(*emitProof) != "" {
        proof, err := writeDelegatedRunProof(...)
        result.Artifacts = append(result.Artifacts, proof)
    }
    
    return runErr
}
```

#### 2.2.2 SSHLease路径（AWS/Azure/本地容器等）

```go
sshBackend, ok := backend.(SSHLeaseBackend)
// 1. 获取租约
lease, err := sshBackend.Acquire(ctx, AcquireRequest{
    Repo: repo, Options: options, Keep: *keep, Reclaim: *reclaim,
    RequestedSlug: requestedSlug,
    OnAcquired: func(acquired LeaseTarget) error {
        // 控制器身份确认
        acknowledgeControllerAcquireIdentity(...)
    },
})

// 2. 同步工作区
if !*noSync {
    syncWorkspace(ctx, target, workdir, repo, ...)
}

// 3. 构建远程命令
remote := linuxRemoteCommandWithEnvFiles(workdir, runEnv, envFiles, command)

// 4. 执行（流式）
stdout := io.MultiWriter(a.Stdout, &logBuffer, stdoutEvents, stdoutTail)
stderr := io.MultiWriter(a.Stderr, &logBuffer, stderrEvents, stderrTail)
code, streamErr := runSSHStreamResult(ctx, target, remote, stdout, stderr)

// 5. 结果处理
result := RunResult{ExitCode: code, ...}
recorder.Failed(runFailure)
```

### 2.3 远程命令构建

```go
// Linux
func linuxRemoteCommandWithEnvFiles(workdir, runEnv, envFiles []string, command []string) string {
    return fmt.Sprintf(`set -eu
%s
cd %s
%s
`, envFileScript(runEnv, envFiles), workdir, strings.Join(command, " "))
}

// Windows
func windowsRemoteCommandWithEnvFiles(workdir, runEnv, envFiles []string, command []string) string {
    return fmt.Sprintf(`$ErrorActionPreference = "Stop"
%s
Set-Location %s
%s
`, envFileScript(runEnv, envFiles), workdir, strings.Join(command, " "))
}
```

## 3. SSH远程执行架构

### 3.1 sshTransportPreparation

```go
type sshTransportPreparation struct {
    command string
    input   *replayableSSHInput
    direct  io.ReadSeeker
}
```

**核心方法**：
- `run(ctx, target, connectTimeout, connectionAttempts, stdout, stderr)`：主执行循环
- `runOnce(ctx, target, ...)`：单次SSH执行
- `reset()`：重置输入（支持重试）
- `close()`：清理资源

### 3.2 执行流程

```go
func (p *sshTransportPreparation) run(ctx context.Context, target SSHTarget, ...) error {
    multiplexed := runtime.GOOS != "windows" && !target.AuthSecret && !target.NoControlMaster
    
    for attempt := 0; ; attempt++ {
        probe := target
        if attempt == 2 {
            probe.NoControlMaster = true  // 第三次尝试禁用 multiplexing
        }
        muxFailure, err := p.runOnce(ctx, probe, connectTimeout, connectionAttempts, stdout, stderr, multiplexed && attempt < 2)
        if err == nil || ctx.Err() != nil || exitCode(err) != 255 || !muxFailure || attempt == 2 {
            return err
        }
    }
}
```

**设计要点**：
- 最多3次尝试（前2次用multiplexed SSH，第3次禁用）
- SSH mux failure自动检测（`sshMuxFailureDetector`）
- 端口fallback（`sshPortCandidates`）

### 3.3 SSH参数

```go
func sshBaseArgsWithOptions(target SSHTarget, connectTimeout, connectionAttempts string) []string {
    args := append(sshForwardingDenyArgs(),  // ForwardAgent=no, ForwardX11=no
        "-o", "BatchMode=yes",
        "-o", "ConnectTimeout="+connectTimeout,  // 10s
        "-o", "ConnectionAttempts="+connectionAttempts,  // 3次
        "-o", "ServerAliveInterval=15",
        "-o", "ServerAliveCountMax=2",
        "-p", target.Port,
    )
    // Windows禁用ControlMaster（Unix domain socket不支持）
    // 其他平台：ControlPersist=yes复用连接
}
```

## 4. CoordinatorClient通信协议

### 4.1 客户端结构

```go
type CoordinatorClient struct {
    BaseURL          string
    Token            string
    TokenCommand     []string
    Access           AccessConfig
    Client           *http.Client
    ChildEnvDenylist []string
}
```

**认证方式**：
- `Token`：静态bearer token
- `TokenCommand`：动态token命令（如`pass show crabbox/token`）
- `Access`：Cloudflare Access service token

### 4.2 核心API

| 方法 | 路径 | 作用 |
|------|------|------|
| `Whoami` | `GET /v1/whoami` | 获取当前身份 |
| `StartGitHubLogin` | `POST /v1/auth/github/start` | 启动GitHub OAuth |
| `PollGitHubLogin` | `POST /v1/auth/github/poll` | 轮询OAuth状态 |
| `Lease` | `POST /v1/leases` | 创建租约 |
| `GetLease` | `GET /v1/leases/{id}` | 获取租约状态 |
| `ReleaseLease` | `DELETE /v1/leases/{id}` | 释放租约 |
| `BorrowReadyPoolLease` | `POST /v1/ready-pools/{pool}/borrow` | 从ready pool借用租约 |
| `RunLogs` | `GET /v1/runs/{id}/logs` | 获取运行日志 |
| `WebVNCStatus` | `GET /v1/leases/{id}/webvnc-status` | WebVNC状态 |
| `PostGitHubPRComment` | `POST /v1/integrations/github/pr-comment` | PR评论 |

### 4.3 WebSocket Bridge

```go
type CoordinatorWebSocketBridge struct {
    URL     string
    Token   string
    Conn    *websocket.Conn
    Send    chan []byte
    Receive chan []byte
}
```

**用途**：
- WebVNC桥接（浏览器VNC通过WebSocket转发）
- 实时事件流（lease状态变化、运行日志）
- Tailscale元数据同步

### 4.4 令牌刷新

```go
func (c *CoordinatorClient) freshToken(ctx context.Context) (string, error) {
    if len(c.TokenCommand) > 0 {
        ctx, cancel := context.WithTimeout(ctx, coordinatorTokenCommandTimeout)
        defer cancel()
        cmd := exec.CommandContext(ctx, c.TokenCommand[0], c.TokenCommand[1:]...)
        out, err := cmd.Output()
        if err != nil {
            return "", fmt.Errorf("token command failed: %w", err)
        }
        return strings.TrimSpace(string(out)), nil
    }
    return c.Token, nil
}
```

**设计要点**：
- 支持动态token刷新（如pass、age等secret manager）
- 每次请求前调用`freshToken()`获取最新token
- 限制最大16KB响应

## 5. 流式输出与记录

### 5.1 MultiWriter管道

```go
stdout := io.MultiWriter(
    a.Stdout,          // 实时输出到控制台
    &logBuffer,        // 保留在内存（用于failure tail）
    stdoutEvents,      // 发送到coordinator（事件流）
    stdoutTail,        // 保留最后N行（用于failure报告）
    stdoutPhaseWriter, // 阶段标记（command_start/test等）
    attestDigest,      // SHA256摘要（用于receipt）
)
```

### 5.2 runLogBuffer

```go
type runLogBuffer struct {
    mu        sync.Mutex
    buf       bytes.Buffer
    limit     int
    truncated bool
}
```

- 限制最大保留字节数（防止OOM）
- 溢出时`truncated=true`，摘要不可信
- `String()`在truncated时返回空（防止泄露不完整日志）

### 5.3 StreamTailBuffer

```go
type streamTailBuffer struct {
    mu        sync.Mutex
    lines     []string
    maxLines  int
}
```

- 环形缓冲区保留最后N行
- 用于failure时打印tail

## 6. 安全设计

### 6.1 SSH安全

| 措施 | 实现 |
|------|------|
| 禁用Agent转发 | `ForwardAgent=no` |
| 禁用X11转发 | `ForwardX11=no`, `ForwardX11Trusted=no` |
| BatchMode | 不交互式提示密码 |
| 连接复用 | ControlMaster（非Windows） |
| HostKey校验 | `sshHostKeyVerificationArgs` |
| 端口fallback | `sshPortCandidates` |

### 6.2 凭证隔离

```go
func commandRunnerWithChildCredentialBoundary(next CommandRunner, denied []string) CommandRunner {
    return childCredentialBoundaryCommandRunner{
        next:   next,
        denied: denied,  // 从子进程环境变量中剥离
    }
}
```

**denylist包含**：
- `CRABBOX_COORDINATOR_TOKEN`
- `CRABBOX_ACCESS_TOKEN`
- 其他provider凭证

### 6.3 运行时所有权

```go
type controllerAcquireIdentity struct {
    Provider string
    LeaseID  string
    Slug     string
}

func acknowledgeControllerAcquireIdentity(ctx context.Context, identity controllerAcquireIdentity) error {
    // 通过HTTP header发送给coordinator
    // 验证租约所有权
}
```

- 每次acquire时发送身份确认
- 防止租约劫持
- 支持`--lease-id`幂等性

## 7. 与OpenClaw主仓的集成

### 7.1 数据流

```
OpenClaw (crabbox extension)
    ↓ RunRequest{Command, ArtifactGlobs, Env}
Crabbox CLI
    ↓ Acquire → Sync → SSH
远程Runner
    ↓ 执行命令
    ↓ 流式stdout/stderr
OpenClaw Gateway
    ↓ 审批流（如需）
用户/Agent
```

### 7.2 关键集成点

| OpenClaw | Crabbox | 协议 |
|----------|---------|------|
| `RunRequest.Command` | `run -- <command>` | CLI argv |
| `RunRequest.ArtifactGlobs` | `artifacts collect` | glob匹配 |
| `RunRequest.Env` | `--env` | 环境变量 |
| `RunRequest.Script` | `--script` | stdin/base64 |
| `LeaseTarget` | `LeaseOptions` | JSON序列化 |

### 7.3 CUA Bridge协议

```go
// OpenClaw cua-computer extension
type CuaComputerProvider {
    run(ctx, req) (result, error)
}

// Crabbox cua provider
type backend struct {
    spec ProviderSpec
    cfg  Config
    rt   Runtime
}

func (b backend) Run(ctx context.Context, req RunRequest) (RunResult, error) {
    // 1. 解析CUA lease
    // 2. 启动CUA driver（stdio JSON-RPC）
    // 3. 转发GUI自动化任务
    // 4. 收集结果
}
```

## 8. 核心结论

1. **run命令是Crabbox的核心**：4249行，处理delegated/SSH双路径、sync、streaming output、artifacts、proof、receipt
2. **SSH架构健壮**：3次重试、multiplexing fallback、mux failure检测、端口fallback
3. **CoordinatorClient是控制面**：REST API + WebSocket，支持brokered providers、ready pool、WebVNC
4. **流式输出设计精良**：MultiWriter管道（console/log/events/tail/attest），支持failure tail和receipt
5. **安全边界清晰**：SSH参数白名单、凭证环境变量隔离、运行时所有权确认
