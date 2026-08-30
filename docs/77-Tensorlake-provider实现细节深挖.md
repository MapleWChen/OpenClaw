---
title: Tensorlake provider实现细节深挖
summary: 对 Crabbox CLI 中 Tensorlake provider 的完整实现分析，包含架构、DelegatedRun 模式、Firecracker 沙箱、RunSession 等核心细节。
type: 报告
status: 有效
updated: 2026-08-30
---

# Tensorlake provider实现细节深挖

## 一、架构概览

```go
func (Provider) Spec() core.ProviderSpec {
    return core.ProviderSpec{
        Name:             "tensorlake",
        Family:           "firecracker",
        Kind:             core.ProviderKindDelegatedRun,
        Targets:          []core.TargetSpec{{OS: core.TargetLinux}},
        Features:         core.FeatureSet{core.FeatureRunSession},
        Coordinator:      core.CoordinatorNever,
        ClassDisposition: core.ProviderClassDispositionUnmapped,
    }
}
```

**关键特性**：
- **仅 Linux**：无 Windows/macOS 支持
- **DelegatedRun 模式**：`ProviderKindDelegatedRun`，非传统 SSH lease
- **Firecracker 沙箱**：基于 Firecracker 微虚拟机
- **RunSession**：支持会话保持
- **Coordinator 不支持**：`CoordinatorNever`
- **Class Unmapped**：无标准化 class profiles
- **别名**：`tl`、`tensorlake-sbx`

---

## 二、配置选项

| Flag | 说明 |
|------|------|
| `--tensorlake-cli` | Tensorlake CLI 路径 |
| `--tensorlake-parent-id` | 父项目 ID |
| `--tensorlake-subnet-id` | VPC 子网 ID |
| `--tensorlake-region` | 区域 |
| `--tensorlake-platform` | 计算平台 |
| `--tensorlake-preset` | 实例 preset |
| `--tensorlake-image-family` | 镜像家族 |
| `--tensorlake-image` | 镜像 ID |
| `--tensorlake-user` | SSH 用户 |
| `--tensorlake-disk-size-gib` | 磁盘大小（GiB） |
| `--tensorlake-public-ip` | 公网 IP（`dynamic` 或 `none`） |
| `--tensorlake-workdir` | 工作目录（必需绝对路径） |
| `--tensorlake-ssh-keys` | SSH key 名称列表 |

### 2.1 环境变量

| 变量 | 说明 |
|------|------|
| `TL_` 前缀 | Tensorlake CLI 认证配置 |

### 2.2 工作目录限制

```go
func tensorlakeWorkdir(cfg Config) (string, error) {
    workdir := strings.TrimSpace(cfg.Tensorlake.Workdir)
    if workdir == "" {
        workdir = "/workspace/crabbox"
    }
    clean := path.Clean(workdir)
    if !strings.HasPrefix(clean, "/") {
        return "", exit(2, "tensorlake workdir %q must be an absolute path", workdir)
    }
    switch clean {
    case "/", "/bin", "/dev", "/etc", "/home", "/lib", "/lib64", "/opt", "/proc", "/root", "/sbin", "/sys", "/tmp", "/usr", "/var", "/workspace":
        return "", exit(2, "tensorlake workdir %q is too broad; choose a dedicated subdirectory", clean)
    }
    return clean, nil
}
```

工作目录必须是绝对路径，且不能是系统根目录。

---

## 三、租约生命周期

### 3.1 Warmup

```go
func (b *tensorlakeBackend) Warmup(ctx context.Context, req WarmupRequest) error {
    // 1. 创建 Tensorlake CLI
    // 2. 创建沙箱
    // 3. 输出 lease 信息
    // 4. 输出 warmup 耗时
}
```

**创建沙箱**：
```go
func (b *tensorlakeBackend) createSandbox(ctx context.Context, cli *tensorlakeCLI, repo Repo, reclaim bool, requestedSlug string) (string, string, string, string, error) {
    name := newSandboxName(repo)
    sandboxID, err := cli.createSandbox(ctx, name)
    leaseID := leasePrefix + sandboxID
    slug, err := allocateClaimLeaseSlug(leaseID, requestedSlug)
    claimLeaseForRepoProviderPond(leaseID, slug, providerName, b.cfg.Pond, repo.Root, b.cfg.IdleTimeout, reclaim)
    return leaseID, sandboxID, name, slug, nil
}
```

### 3.2 Run

```go
func (b *tensorlakeBackend) Run(ctx context.Context, req RunRequest) (RunResult, error) {
    // 1. 验证 sync 选项兼容性
    // 2. 获取 workdir
    // 3. 创建或复用沙箱
    // 4. 同步工作区（除非 --no-sync）
    // 5. 构建命令
    // 6. 上传环境变量（如有）
    // 7. 执行命令（流式输出）
    // 8. 清理沙箱（如非 keep）
}
```

**执行流程**：
```go
func (b *tensorlakeBackend) Run(ctx context.Context, req RunRequest) (RunResult, error) {
    if req.ID == "" {
        // 创建新沙箱
        leaseID, sandboxID, name, slug, err = b.createSandbox(ctx, cli, req.Repo, req.Reclaim, req.RequestedSlug)
        acquired = true
        shouldStop = acquired && !req.Keep
    } else {
        // 复用已有沙箱
        leaseID, sandboxID, slug, err = resolveLeaseID(req.ID, req.Repo.Root, req.Reclaim, b.cfg.IdleTimeout)
    }
    
    // 同步工作区
    if !req.NoSync {
        syncPhases, syncDuration, err = b.syncWorkspace(ctx, cli, sandboxID, req, workdir)
    }
    
    // 执行命令
    exitCode, runErr := cli.execStream(ctx, sandboxID, workdir, command, b.rt.Stdout, b.rt.Stderr)
    
    // 清理
    if shouldStop {
        cli.terminate(context.Background(), sandboxID)
        removeLeaseClaim(leaseID)
    }
}
```

### 3.3 Stop

```go
func (b *tensorlakeBackend) Stop(ctx context.Context, req StopRequest) error {
    cli.terminate(ctx, sandboxID)
    removeLeaseClaim(leaseID)
}
```

### 3.4 List

```go
func (b *tensorlakeBackend) List(ctx context.Context, req ListRequest) ([]LeaseView, error) {
    ids, err := cli.listIDs(ctx)
    for _, id := range ids {
        leaseID := leasePrefix + id
        claim, ok, err := resolveLeaseClaim(leaseID)
        if ok && claim.Provider == providerName {
            servers = append(servers, Server{...})
        }
    }
}
```

---

## 四、CLI 驱动架构

### 4.1 CLI Runner

Tensorlake provider 通过 CLI 与 Tensorlake 服务交互：

```go
type tensorlakeCLI struct {
    cfg  Config
    rt   Runtime
}

func (c *tensorlakeCLI) createSandbox(ctx context.Context, name string) (string, error)
func (c *tensorlakeCLI) terminate(ctx context.Context, sandboxID string) error
func (c *tensorlakeCLI) listIDs(ctx context.Context) ([]string, error)
func (c *tensorlakeCLI) describe(ctx context.Context, sandboxID string) (string, error)
func (c *tensorlakeCLI) execStream(ctx context.Context, sandboxID, workdir string, command []string, stdout, stderr io.Writer) (int, error)
func (c *tensorlakeCLI) uploadFile(ctx context.Context, sandboxID, remotePath string, content []byte) error
```

### 4.2 状态监控

```go
func (b *tensorlakeBackend) Status(ctx context.Context, req StatusRequest) (StatusView, error) {
    for {
        out, describeErr := cli.describe(ctx, sandboxID)
        state := parseDescribeState(out)
        ready := describeErr == nil && isReadyState(state)
        if !req.Wait || view.Ready {
            return view, nil
        }
        if b.now().After(deadline) {
            return StatusView{}, exit(5, "timed out waiting for tensorlake sandbox %s to become ready", sandboxID)
        }
        time.Sleep(2 * time.Second)
    }
}
```

支持等待沙箱就绪（`--wait`），轮询间隔 2 秒。

---

## 五、RunSession 与会话管理

### 5.1 Session Handle

```go
type RunSessionHandle struct {
    Provider       string
    LeaseID        string
    Slug           string
    Reused         bool
    Kept           bool
    CleanupCommand string
}
```

Session 包含：
- Provider 标识
- Lease ID
- Slug
- 是否复用
- 是否保留
- 清理命令

### 5.2 清理命令

```go
func tensorlakeCleanupCommand(leaseID string) string {
    return "tensorlake sbx rm --force " + strings.TrimPrefix(leaseID, leasePrefix)
}
```

---

## 六、工作区同步

### 6.1 Sync 选项

```go
func rejectIncompatibleSyncOptions(req RunRequest) error {
    // 验证 sync 选项兼容性
}
```

### 6.2 同步阶段

```go
type timingPhase struct {
    Name    string
    Skipped bool
    Reason  string
}
```

同步过程分为多个阶段，可追踪耗时。

---

## 七、安全设计

### 7.1 沙箱名称生成

```go
func newSandboxName(repo Repo) string {
    base := normalizeLeaseSlug(repo.Name)
    maxBase := maxSandboxNameLen - len(namePrefix) - 1 - sandboxNameSuffixLen
    if len(base) > maxBase {
        base = strings.Trim(base[:maxBase], "-")
    }
    return namePrefix + base + "-" + randomSuffix()
}
```

沙箱名称格式：`tl-<repo-slug>-<random>`，限制 63 字符。

### 7.2 Lease ID 格式

```go
const leasePrefix = "tlsbx_"
```

Tensorlake 的 lease ID 以 `tlsbx_` 开头。

### 7.3 命令构建

```go
func buildCommand(command []string, shellMode bool) ([]string, error) {
    if shellMode {
        return []string{"bash", "-lc", strings.Join(command, " ")}, nil
    }
    if shouldUseShell(command) || leadingEnvAssignment(command) {
        return []string{"bash", "-lc", shellScriptFromArgv(command)}, nil
    }
    return command, nil
}
```

自动判断是否需要 shell 包装。

---

## 八、与 GCP/Linode/OVH/Scaleway/Lambda/Nebius/Azure/Hetzner 对比

| 维度 | Tensorlake | GCP | Linode | OVH | Scaleway | Lambda | Nebius | Azure | Hetzner |
|------|------------|-----|--------|-----|----------|--------|--------|-------|---------|
| 模式 | DelegatedRun | SSHLease | SSHLease | SSHLease | SSHLease | SSHLease | SSHLease | SSHLease | SSHLease |
| OS | Linux only | Linux only | Linux only | Linux only | Linux only | Linux only | Linux only | Linux + Windows | Linux only |
| Tailscale | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ✅ | ✅ |
| Coordinator | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ |
| Class Profiles | Unmapped | 动态内存比 | Uniform | Uniform | Uniform | Unmapped | Unmapped | 固定机型表 | 固定机型表 |
| 底层技术 | Firecracker | GCP VM | KVM | VMware | KVM | MicroVM | KVM | Hyper-V | KVM |
| 驱动方式 | CLI | REST API | REST API | REST API | SDK | REST API | CLI | SDK | REST API |
| 会话保持 | ✅ RunSession | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ |
| 工作区同步 | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| 默认 GPU | ❌ | 可选 | ❌ | ❌ | 可选 | A10 | ❌ | 可选 | ❌ |

---

## 九、可二次开发点

| 方向 | 说明 |
|------|------|
| **Windows 支持** | 扩展 `Targets` 添加 Windows |
| **Coordinator 支持** | 实现 `CoordinatorSupported` 以支持 brokered 模式 |
| **Class Profiles** | 添加标准化 class 映射 |
| **Tailscale 支持** | 实现 `--tailscale` 支持 |
| **Checkpoint 支持** | 实现 Firecracker 快照 checkpoint |
| **GPU 支持** | 添加 GPU preset 支持 |
| **直接 API 调用** | 替代 CLI 驱动，提高性能和可靠性 |
| **持久化存储** | 支持挂载持久化卷 |
| **网络配置** | 支持自定义 VPC/子网 |
