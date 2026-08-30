---
title: Crabbox provider实现细节深挖
summary: 三大代表性provider实现细节对比：AWS（SSHLease/EC2生命周期/多区域/AMI-EBS checkpoint）、LocalContainer（Docker/Podman/固定租约/pending claim状态机/docker commit）、Cloudflare（DelegatedRun/Container实例/本地claim/自动销毁）
type: 方案
status: 有效
updated: 2026-08-29
---

# Crabbox provider实现细节深挖

Crabbox 的 80+ provider 统一实现 `core.Provider` 接口，但不同 Kind（SSHLease / DelegatedRun / ServiceControl）的实现差异极大。本章选取三个代表性 provider 深挖：**AWS**（SSHLease 标杆）、**LocalContainer**（本地容器混合模式）、**Cloudflare**（DelegatedRun 标杆）。

---

## 1. AWS Provider（SSHLease 标杆）

### 1.1 架构概览

```
aws/
├── provider.go      (13.7KB) — Provider 接口实现、class profiles、instance type 映射
├── backend.go       (43.2KB) — 核心生命周期：Acquire/Resolve/Release/Touch/Cleanup
├── stop_replay.go   (5.6KB)  — Stop replay 机制
└── backend_test.go  (88.6KB) —  comprehensive tests
```

**Kind**: `ProviderKindSSHLease`  
**Targets**: Linux / Windows(normal/wsl2) / macOS  
**Features**: SSH, CrabboxSync, Cleanup, Desktop, Browser, Code, RunSession  
**Coordinator**: Supported  
**ClassDisposition**: Mapped

### 1.2 核心接口实现

#### Provider 接口

```go
type Provider struct{}
```

- **Name()**: `"aws"`
- **Spec()**: 返回完整 ProviderSpec，包含 Targets、Features、Coordinator 支持
- **ClassProfiles()**: 为每个 canonical class × target OS × architecture 组合生成 profile
  - Linux AMD64: c7a/c7i/c7g 等（tiny → beast）
  - Linux ARM64: c7g/m7g/r7g 系列
  - Windows: m7a/m7i/m8i + t3 系列（normal/WSL2）
  - macOS: mac1.metal / mac2.metal / mac-m4.max 等
- **Configure()**: 返回 `NewAWSLeaseBackend(spec, cfg, rt)`

#### Instance Type 映射

AWS 提供**6 级 class**（tiny/small/standard/fast/large/beast）+ **3 种架构**（AMD64/ARM64/Mac）+ **Windows 模式**（normal/WSL2），共数十种实例类型候选：

| Class | Linux AMD64 候选 | Linux ARM64 候选 | Windows 候选 |
|-------|------------------|------------------|--------------|
| tiny | m7a.large, c7a.xlarge, t3.small | m7g.large, c7g.xlarge, t4g.small | m7a.large, t3.large |
| standard | c7a.8xlarge, m7a.8xlarge | c7g.8xlarge, m7g.8xlarge | m7i.large, m7a.large |
| beast | c7a.48xlarge, r7a.48xlarge | c7g.16xlarge | m7i.4xlarge |

**memoryGiBPerVCPU** 映射：c7a/c7g/c7i/c8i = 2 GiB/vCPU；m7a/m7g/m7i/m8i = 4 GiB/vCPU；r7a/r7g/r8i = 8 GiB/vCPU。

### 1.3 租约获取（Acquire）

#### 普通 Acquire

```go
func (b *awsLeaseBackend) Acquire(ctx context.Context, req AcquireRequest) (LeaseTarget, error) {
    if req.RequestedLeaseID != "" {
        return b.acquireFixed(ctx, req)  // 固定租约ID
    }
    return acquireAttemptsRetry(b.RT, req.Keep, func() (LeaseTarget, error) {
        return b.acquireOnce(ctx, req.Keep, req.RequestedSlug)
    })
}
```

**acquireOnce 流程**：

1. **区域选择**：`chooseAWSRegion` — Spot 实例时调用 `SpotPlacementScores` 选择最优区域
2. **创建 AWS 客户端**：`newAWSClient(ctx, cfg)`
3. **列出跨区域服务器**：`b.listAcrossRegions(ctx)` — 扫描所有配置区域
4. **分配 slug**：`allocateDirectLeaseSlug(leaseID, requestedSlug, servers)`
5. **生成 SSH key**：`ensureTestboxKeyForConfig(cfg, leaseID)`
6. **配置 SSH CIDRs**：`ensureAWSSSHCIDRs(ctx, &cfg)`
7. **创建服务器**：`client.CreateServerWithFallback(ctx, cfg, publicKey, leaseID, slug, keep, ...)`
   - 支持 fallback：若首选类型不可用，自动尝试其他类型
8. **等待 IP**：`client.WaitForServerIP(ctx, server.CloudID)`
9. **标注区域**：`annotateAWSServerRegion(server, cfg.AWSRegion)`
10. **获取账户 ID**：`client.CallerAccountID(ctx)`
11. **Tailscale 配置**：若启用，设置 hostname
12. **SSH target 构建**：`sshTargetForBootstrap(cfg, server.PublicNet.IPv4.IP, leaseID, slug)`
13. **Windows Desktop 启动**：`bootstrapAWSWindowsDesktop(ctx, cfg, &target, publicKey, ...)`
14. **打标签**：`client.SetTags(ctx, server.CloudID, server.Labels)` — 持久化 Crabbox 所有权标签
15. **回滚保护**：若中间失败，`cleanupAWSCreatedResources` 删除已创建的 EC2 实例和 key pair

#### 固定租约ID Acquire（acquireFixed）

支持**幂等性固定租约**（`cbx_<12 hex>`），核心机制：

```go
core.AcquireFixedLease(core.FixedAcquireOptions{...}, func(ctx, claim, exists) {
    // 1. 创建/验证 AWS 客户端
    // 2. 计算 fingerprint（cfg + SSH public key + slug）
    // 3. 若已存在 claim，验证 fingerprint 匹配
    // 4. 若不存在，分配 slug
    return core.FixedLeaseBinding{ProviderScope, Slug, Fingerprint}
}, func(ctx, claim, intent, persist) {
    // 实际创建/复用逻辑
})
```

**Durable Launch Attempt**：每次创建尝试记录到 `intent.Attempt["aws"]`（JSON 序列化），包含 region/serverType/imageID/securityGroupID/clientToken/parametersSHA256。失败时记录到 `intent.FailedAttempts`，支持**终端拒绝**（terminal rejection）和**重试**。

**身份验证**：释放时验证 `fixed_intent_sha256`、`aws_account_id`、provider key、region、server type 全部匹配。

### 1.4 租约释放（ReleaseLease）

```go
func (b *awsLeaseBackend) ReleaseLease(ctx context.Context, req ReleaseLeaseRequest) error {
    // 1. 验证 Crabbox 所有权标签
    // 2. 读取 local claim
    // 3. 若为 fixed lease 且已释放 → 返回 terminal receipt
    // 4. 若为 fixed lease → FinalizeAfterCleanup
    // 5. 否则 → RemoveLeaseClaimIfUnchangedAfter + deleteServer
}
```

**固定租约释放流程**：
1. `requireExactAWSClaim` — 严格验证 server labels 与 local claim 完全匹配
2. `fixedAWSLeaseKind.FinalizeAfterCleanup` — 更新 claim 状态为 `released`
3. `deleteClaimedAWSServerWithClient` — 删除 EC2 实例 + SSH key

**Cleanup（清理孤儿）**：
- 扫描所有 AWS 标签的租约
- 验证账户匹配（`awsClaimMatchesCurrentAccount`）
- 处理实例已终止但 claim 残留的情况（`deleteMissingClaimedAWSResourcesWithClient`）

### 1.5 Checkpoint 支持

AWS 支持两种 checkpoint kind：

| Kind | 策略 | 适用场景 |
|------|------|----------|
| `CheckpointKindAWSAMI` | AMI 镜像 | Linux/macOS、direct 模式 |
| `CheckpointKindAWSEBS` | EBS 快照 | Linux、Coordinator 模式 |

- **Windows**：仅支持 AMI（image strategy）
- **macOS**：仅支持 AMI，且需 `HostID`（专用主机）
- **Direct 模式**：`Direct: true`（无 Coordinator）
- **Coordinator 模式**：AMI 或 EBS 均可

### 1.6 特色机制

- **多区域扫描**：`listAcrossRegions` 同时查询多个 AWS 区域
- **Spot Placement Scores**：Spot 实例时自动选择可用性最高的区域
- **固定租约幂等**：通过 fingerprint + durable launch attempt 实现
- **标签持久化**：所有 Crabbox 元数据存储在 EC2 tags 中（lease/slug/account/region/key_pair_id）
- **回滚保护**：acquire 失败时自动清理已创建的资源和 key

---

## 2. LocalContainer Provider（本地容器混合模式）

### 2.1 架构概览

```
localcontainer/
├── provider.go        (7.6KB)  — Provider 接口、class profiles、checkpoint 能力
├── backend.go         (157KB)  — 核心生命周期 + Docker/Podman 操作
├── checkpoint.go      (28.2KB) — Docker commit checkpoint
├── fixed_lease.go     (14.6KB) — 固定租约实现
├── flags.go           (4.2KB)  — CLI flags
├── cleanup_*_test.go  (多个)   — Cleanup 专项测试
└── backend_test.go    (311KB)  —  comprehensive tests
```

**Kind**: `ProviderKindSSHLease`  
**Targets**: Linux only  
**Features**: SSH, CrabboxSync, Cleanup, Desktop, Browser, CacheVolume, Checkpoint, Fork, RunSession  
**Coordinator**: Never  
**ClassDisposition**: Unmapped

### 2.2 核心接口实现

#### Provider 接口

```go
type Provider struct{}
```

- **Name()**: `"local-container"`
- **Aliases()**: `["docker", "container", "local-docker"]`
- **Spec()**: 仅 Linux，无 Coordinator，支持 Checkpoint/Fork
- **ClassProfiles()**: Unmapped（直接使用 instance type）
- **Configure()**: 验证 target=linux，拒绝 tailscale，返回 `newBackend(spec, cfg, rt)`

#### 固定租约ID（Fixed Lease）

```go
func (b *backend) SupportsRequestedLeaseID() bool { return true }
```

LocalContainer 支持固定租约ID，通过 `acquireFixed` 实现幂等性：
- 若容器已存在且标签匹配 → 复用
- 若不存在 → 创建新容器

#### Pending Claim 状态机

LocalContainer 使用**两阶段 claim** 模式：

```
provisioning → ready
```

**provisioning 状态**：
- `state = "provisioning"`
- `recovery = "ssh-readiness-pending"`
- `bootstrap_owned = "true"` / `ssh_key_owned = "true"`
- `bootstrap_dir = <临时目录>`

**ready 状态**：
- `state = "ready"`
- 删除 `recovery` 标签
- `core.SetServerLeaseClaimSnapshot` 记录快照

**recovery 机制**：
- `reconcileReadinessFailure` — SSH 就绪失败时保留容器（`--keep`）或回滚
- `reconcileChangedClaim` — claim 被外部修改时恢复

### 2.3 租约获取（Acquire）

```go
func (b *backend) Acquire(ctx context.Context, req core.AcquireRequest) (core.LeaseTarget, error) {
    // 1. 验证/捕获 runtime scope（Docker/Podman 上下文）
    // 2. 生成 leaseID
    // 3. 列出现有容器
    // 4. 分配 slug
    // 5. 生成 SSH key
    // 6. 创建容器（b.createContainer）
    // 7. 发布 pending claim
    // 8. 验证容器（inspectContainer）
    // 9. 等待 endpoint（waitForContainerEndpoint）
    // 10. 等待 SSH ready（waitForExactContainerSSHReady）
    // 11. 更新 claim 为 ready
}
```

**关键特性**：

- **Runtime Scope 验证**：`captureRuntimeScope` 捕获 Docker/Podman 运行时标识（context/daemon），防止跨运行时误操作
- **Checkpoint Fork 支持**：若提供 checkpoint metadata，验证 fork 来源
- **容器身份验证**：`validateObservedContainer` 确保容器 ID/name/labels 匹配
- **回滚机制**：创建失败时 `rollbackUnclaimedContainer` 删除容器 + bootstrap 目录

### 2.4 Checkpoint 支持

LocalContainer 支持 **Docker commit** 作为 checkpoint：

```go
func (Provider) NativeCheckpointCapability(req core.NativeCheckpointRequest) (core.NativeCheckpointCapability, bool) {
    if leaseUsesDockerSocket(req.Server, req.Config.LocalContainer.DockerSocket) {
        return core.NativeCheckpointCapability{}, false  // docker socket 模式不支持
    }
    if !isDockerRuntime(leaseRuntime(req.Server, req.Config.LocalContainer.Runtime)) {
        return core.NativeCheckpointCapability{}, false
    }
    return core.NativeCheckpointCapability{Kind: core.CheckpointKindDockerCommit, Direct: true}, true
}
```

**Fork 配置**：
- 从 Docker image ID + tag 恢复
- 验证 metadata 中的 `user` + `workRoot`（fork 前必需）
- 恢复 `runtime`、`user`、`workRoot`、`docker_socket=false`

### 2.5 失败证据收集

```go
func (b *backend) BeginRunFailureEvidence(ctx context.Context, req core.RunFailureEvidenceRequest) {
    // 读取 cgroup OOM 计数器（memory.events / memory.oom_control）
    // 比较运行前后的 oom_kill 计数
    // 若增加 → ResourceExhaustionMemory
}
```

支持通过 cgroup 检测 OOM  Kill。

### 2.6 特色机制

- **Runtime Scope**：捕获并验证 Docker/Podman 运行时身份，防止跨上下文操作
- **Pending Claim 状态机**：provisioning → ready，支持 recovery
- **Docker Socket 模式**：容器内可直接访问 host Docker socket（禁用 checkpoint）
- **CacheVolume**：支持持久化缓存卷
- **OOM 证据**：cgroup 计数器检测内存不足

---

## 3. Cloudflare Provider（DelegatedRun 标杆）

### 3.1 架构概览

```
cloudflare/
├── provider.go    (3.8KB) — Provider 接口、class profiles
├── core.go        (4.9KB) — 类型别名 + 工具函数
├── backend.go     (21.3KB) — DelegatedRun 实现
├── client.go      (11.5KB) — Cloudflare API 客户端
├── sync.go        (6.5KB)  — Archive sync 实现
├── flags.go       (1.7KB)  — CLI flags
├── bridge.go      (1.3KB)  — MCP bridge
└── backend_test.go (51KB)
```

**Kind**: `ProviderKindDelegatedRun`  
**Targets**: Linux only  
**Features**: ArchiveSync, Cleanup, RunSession  
**Coordinator**: Never  
**ClassDisposition**: Mapped

### 3.2 核心接口实现

#### Provider 接口

```go
type Provider struct{}
```

- **Name()**: `"cloudflare"`
- **Aliases()**: `["cf"]`
- **Spec()**: DelegatedRun，仅 Linux，无 Coordinator
- **ClassProfiles()**: `UniformLinuxAMD64ClassProfiles({Type: "standard-4"})` — 仅一种类型
- **ServerTypeForConfig()**: `standard-4`（默认），或通过 `NormalizeCloudflareContainerInstanceType` 验证

#### DelegatedRun 实现

Cloudflare 完全走 `DelegatedRunBackend` 路径，无 SSH：

```go
func (b *cloudflareBackend) Run(ctx context.Context, req RunRequest) (RunResult, error) {
    // 1. 拒绝 sync 选项（仅支持 archive sync）
    // 2. 创建工作目录路径
    // 3. 创建 Cloudflare API 客户端
    // 4. 若 ID 为空 → createSandbox（新建容器）
    // 5. 若 ID 非空 → resolveSandboxID（复用现有）
    // 6. 若 acquired && !keep → defer destroySandbox
    // 7. syncWorkspace（archive sync）
    // 8. execStream（远程执行命令）
    // 9. 返回 RunResult
}
```

**关键特性**：

- **无 SSH**：完全通过 Cloudflare Container API 操作
- **自动生命周期**：`acquired && !keep` 时自动销毁
- **Archive Sync**：使用 `createPortableSyncArchive` 打包，不支持 checksum
- **本地 Claim**：存储在 `XDG_STATE_HOME/crabbox/claims/` 目录

### 3.3 租约生命周期

#### Warmup

```go
func (b *cloudflareBackend) Warmup(ctx context.Context, req WarmupRequest) error {
    client := newCloudflareClient(b.cfg, b.rt)
    leaseID, sandbox, slug, err := b.createSandbox(ctx, client, req.Repo, req.Reclaim, req.RequestedSlug)
    // 注意：Cloudflare warmup 不支持 --actions-runner
    // 注意：warmup 后容器一直保留，直到 explicit stop
}
```

#### Run

```go
func (b *cloudflareBackend) Run(ctx context.Context, req RunRequest) (RunResult, error) {
    if req.ID == "" {
        // 新建 sandbox
        leaseID, sandbox, slug, err = b.createSandbox(...)
        acquired = true
    } else {
        // 复用现有
        leaseID, sandboxID, slug, instanceType, err = b.resolveSandboxID(...)
    }
    if shouldStop {
        defer func() {
            client.destroySandbox(cleanupCtx, sandboxID)
            removeLeaseClaim(leaseID)
        }()
    }
    // sync → execStream
}
```

#### Stop

```go
func (b *cloudflareBackend) Stop(ctx context.Context, req StopRequest) error {
    client.destroySandbox(ctx, sandboxID)
    removeLeaseClaim(leaseID)
}
```

#### Cleanup

```go
func (b *cloudflareBackend) Cleanup(ctx context.Context, req CleanupRequest) error {
    claims := localCloudflareClaims()
    for _, claim := range claims {
        sandbox, err := client.getSandbox(ctx, claim.LeaseID)
        if cloudflareTerminalState(sandbox.State) {
            removeLeaseClaim(claim.LeaseID)
        }
    }
}
```

### 3.4 本地 Claim 存储

Cloudflare 使用**文件系统本地 claim**（非 SQLite）：

```go
func localClaimsDir() (string, error) {
    if dir := os.Getenv("XDG_STATE_HOME"); dir != "" {
        return filepath.Join(dir, "crabbox", "claims"), nil
    }
    dir, err := os.UserConfigDir()
    return filepath.Join(dir, "crabbox", "state", "claims"), nil
}
```

每个 claim 是一个 JSON 文件：
```json
{
  "leaseID": "cbx_xxxxxxxxxxxx",
  "slug": "xxx",
  "provider": "cloudflare",
  "instanceType": "standard-4",
  "labels": {...}
}
```

### 3.5 特色机制

- **完全无 SSH**：通过 Cloudflare Container API 创建/执行/销毁
- **自动销毁**：新建租约默认不保留（与 AWS 相反）
- **本地 Claim 文件**：简单 JSON 文件，无需数据库
- **Instance Type 限制**：仅支持 Cloudflare 定义的容器类型（standard-1/2/4/8/16）
- **无 Coordinator**：`CoordinatorNever`
- **Archive Sync**：不支持 git overlay，仅支持 tgz 打包同步

---

## 4. 三大 Provider 对比

| 维度 | AWS | LocalContainer | Cloudflare |
|------|-----|----------------|------------|
| **Kind** | SSHLease | SSHLease | DelegatedRun |
| **部署模式** | Direct/Brokered | Direct | Delegated |
| **Target OS** | Linux/Windows/macOS | Linux only | Linux only |
| **Coordinator** | Supported | Never | Never |
| **SSH** | ✅ | ✅ | ❌ |
| **Checkpoint** | AMI/EBS | Docker commit | ❌ |
| **Fork** | ✅ | ✅ | ❌ |
| **Fixed Lease** | ✅（ durable attempt） | ✅ | ❌ |
| **Sync** | Git Overlay/Manifest | Git Overlay/Manifest | Archive only |
| **Claim 存储** | SQLite | SQLite | JSON 文件 |
| **生命周期** | 手动释放 | 手动释放 | 自动销毁 |
| **Tailscale** | ✅ | ❌ | ❌ |
| **Desktop** | ✅ | ✅ | ❌ |
| **Browser** | ✅ | ✅ | ❌ |

---

## 5. 统一骨架与差异点

### 5.1 统一骨架

所有 provider 遵循相同模式：

```
provider.go
├── init() → RegisterProvider
├── Provider struct{}
├── Name() / Aliases() / Spec()
├── ClassProfiles() / ServerTypeForConfig()
├── RegisterFlags() / ApplyFlags()
├── Configure() → Backend
└── ConfigureDoctor()

backend.go
├── 实现 core.Backend 接口
├── Acquire() / Resolve() / ReleaseLease()
├── Touch() / Cleanup() / Doctor()
└── （可选）NativeCheckpointCapability / ApplyNativeCheckpointForkConfig
```

### 5.2 关键差异

| 差异点 | SSHLease（AWS） | DelegatedRun（Cloudflare） |
|--------|----------------|---------------------------|
| **租约获取** | 创建云资源 + 等待 SSH | 创建 API 资源 + 直接执行 |
| **租约释放** | 删除云资源 + 清理 key | 销毁 API 资源 + 删除 claim 文件 |
| **Sync** | Git Overlay / Manifest | Archive Sync（tgz） |
| **Checkpoint** | 云原生快照（AMI/EBS） | 不支持 |
| **Claim 验证** | 严格（CloudID/Provider/Region/Key） | 宽松（仅 leaseID + sandboxID） |
| **Fixed Lease** | Durable launch attempt + fingerprint | 不支持 |
| **回收** | Cleanup 扫描 + 账户验证 | 扫描 terminal state claim |

---

## 6. 工程亮点

1. **Provider 即策略**：每个 provider 是完整的策略单元，包含资源创建、SSH 配置、checkpoint、cleanup
2. **多态生命周期**：不同 Kind 的 provider 生命周期差异巨大，但接口统一
3. **Fixed Lease 幂等**：AWS 通过 durable launch attempt + fingerprint 实现幂等性
4. **Claim 持久化**：SQLite（SSHLease）+ JSON 文件（DelegatedRun）双模式
5. **Runtime Scope**：LocalContainer 捕获 Docker/Podman 运行时身份，防止跨上下文操作
6. **回滚保护**：AWS 和 LocalContainer 均支持 acquire 失败时自动清理
7. **Cleanup 安全性**：AWS 验证账户匹配 + 精确 claim；LocalContainer 验证容器身份；Cloudflare 验证 terminal state
