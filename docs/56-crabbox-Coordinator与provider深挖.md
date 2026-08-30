---
title: Crabbox Coordinator原生快照API与Azure/GCP provider深挖
summary: 深挖Crabbox Coordinator服务的原生快照API（CreateImage/Image/PromoteImage/DeleteImage/WaitForImage）、Azure provider实现细节（Acquire/Cleanup/Checkpoint）、GCP provider实现细节（Checkpoint）。
type: 报告
status: 有效
updated: 2026-08-29
---

# Crabbox Coordinator原生快照API与Azure/GCP provider深挖

## 1. Coordinator 原生快照 API

Coordinator 是 Crabbox 的**中央控制平面服务**，提供统一的 REST API 管理 lease、image、run、ready pool 等资源。原生快照 API 是 Coordinator 的核心能力之一，允许 brokered provider 通过 Coordinator 创建和管理快照。

### 1.1 API 端点总览

| 方法 | 路径 | 功能 |
|------|------|------|
| POST | /v1/images | 创建 image（从 lease） |
| GET | /v1/images/{id} | 查询 image 状态 |
| POST | /v1/images/{id}/promote | 提升 image 可用性 |
| POST | /v1/images/{id}/promote-catalog | 提升 catalog-only image |
| GET | /v1/images/{id}/fast-snapshot-restore | 查询 Fast Snapshot Restore 状态 |
| DELETE | /v1/images/{id} | 删除 image |
| DELETE | /v1/images/{id}/promote-catalog | 退役 catalog-only image |

### 1.2 CreateImage（创建快照）

**请求**：
```go
func (c *CoordinatorClient) CreateImage(ctx context.Context, leaseID, name string, noReboot bool, strategies ...string) (CoordinatorImage, error)
```

**参数**：
```json
{
  "leaseID": "cbx_xxx",
  "name": "crabbox-myproject-cbx_xxx-20260829-100000",
  "noReboot": true,
  "strategy": "image"
}
```

**流程**：
1. 接收 leaseID、name、noReboot、strategy
2. 调用 provider 的 `CreateNativeCheckpoint`
3. 轮询 image 状态（`waitForImage`，15 秒间隔，超时 45 分钟）
4. 返回 `CoordinatorImage`

### 1.3 Image（查询快照）

**请求**：
```go
func (c *CoordinatorClient) Image(ctx context.Context, imageID string, refs ...CoordinatorImageRef) (CoordinatorImage, error)
```

**响应**：
```go
type CoordinatorImage struct {
    ID                   string                           `json:"id"`
    Name                 string                           `json:"name"`
    State                string                           `json:"state"`
    Provider             string                           `json:"provider"`
    Kind                 string                           `json:"kind"`
    Region               string                           `json:"region"`
    AccountID            string                           `json:"accountId"`
    Project              string                           `json:"project"`
    ResourceID           string                           `json:"resourceID"`
    SnapshotIDs          []string                         `json:"snapshotIds"`
    Direct               bool                             `json:"direct"`
    Target               string                           `json:"target"`
    OSImage              string                           `json:"os"`
    WindowsMode          string                           `json:"windowsMode"`
    ServerType           string                           `json:"serverType"`
    Architecture         string                           `json:"architecture"`
    PromotedAt           string                           `json:"promotedAt"`
    FastSnapshotRestores []CoordinatorFastSnapshotRestore `json:"fastSnapshotRestores"`
    Capabilities         *imageCapabilities               `json:"capabilities"`
    CatalogOnly          bool                             `json:"catalogOnly"`
    VariantSelectors     *imageVariantSelectors           `json:"variantSelectors"`
}
```

### 1.4 PromoteImage（提升可用性）

**请求**：
```go
func (c *CoordinatorClient) PromoteImage(ctx context.Context, imageID string, refs ...CoordinatorImageRef) (CoordinatorImage, error)
```

**两种模式**：
1. `promote`：标准提升，使 image 可用于 fork
2. `promote-catalog`：仅提升 catalog 元数据，不实际创建资源（用于 variant images）

**catalog-only 特性**：
```go
if action == "promote-catalog" {
    req["variantSelectors"] = refs[0].VariantSelectors
}
```

### 1.5 FastSnapshotRestoreStatus（快速恢复状态）

**请求**：
```go
func (c *CoordinatorClient) FastSnapshotRestoreStatus(ctx context.Context, imageID string, refs ...CoordinatorImageRef) (CoordinatorImage, error)
```

**响应**：
```go
type CoordinatorFastSnapshotRestore struct {
    SnapshotID            string `json:"snapshotID"`
    AvailabilityZone      string `json:"availabilityZone"`
    State                 string `json:"state,omitempty"`
    StateTransitionReason string `json:"stateTransitionReason,omitempty"`
}
```

### 1.6 WaitForImage（等待可用）

**实现**：
```go
func waitForImage(ctx context.Context, coord *CoordinatorClient, imageID string, ref CoordinatorImageRef, timeout time.Duration, stderr io.Writer) (CoordinatorImage, error) {
    deadline := time.Now().Add(timeout)
    for {
        image, err := coord.Image(ctx, imageID, ref)
        // 检查状态：available/ready/succeeded/completed → 成功
        // 检查状态：failed/invalid → 失败
        // 超时 → 错误
        // 等待 15 秒后重试
    }
}
```

**状态转换**：
- `pending` → `creating` → `available`（成功）
- `failed` / `invalid` → 错误
- 超时 → `timed out waiting for image`

### 1.7 认证与安全

**Token 认证**：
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

**Token 来源**：
1. 直接配置（`CRABBOX_COORD_TOKEN`）
2. 命令执行（`CRABBOX_COORD_TOKEN_COMMAND`，如 `crabbox auth token`）

**HTTP 客户端配置**：
```go
Client: &http.Client{
    Timeout: coordinatorHTTPTimeout, // 30 分钟
    Transport: &http.Transport{
        Proxy: http.ProxyFromEnvironment,
        DialContext: (&net.Dialer{
            Timeout:   5 * time.Second,
            KeepAlive: 30 * time.Second,
        }).DialContext,
        TLSHandshakeTimeout:   10 * time.Second,
        ResponseHeaderTimeout: coordinatorHTTPTimeout,
        IdleConnTimeout:       90 * time.Second,
    },
}
```

### 1.8 REST API 完整列表

**Lease 管理**：
- POST /v1/leases - 创建 lease
- PUT /v1/leases/{id} - 确保 lease 存在（幂等）
- PUT /v1/leases/{id}/registration - 注册 lease
- GET /v1/leases/{id} - 查询 lease
- DELETE /v1/leases/{id} - 释放 lease
- POST /v1/leases/{id}/touch - 续期 lease
- POST /v1/leases/{id}/tailscale - 更新 Tailscale 配置

**Image 管理**：
- POST /v1/images - 创建 image
- GET /v1/images/{id} - 查询 image
- POST /v1/images/{id}/promote - 提升 image
- DELETE /v1/images/{id} - 删除 image

**Run 管理**：
- POST /v1/runs - 创建 run
- POST /v1/runs/{id}/finish - 完成 run
- GET /v1/runs/{id} - 查询 run
- GET /v1/runs/{id}/logs - 查询 run 日志
- GET /v1/runs/{id}/events - 查询 run 事件

**Ready Pool**：
- GET /v1/ready-pools - 列出 ready pools
- GET /v1/ready-pools/{key} - 查询 pool
- POST /v1/ready-pools/{key}/register - 注册 lease
- POST /v1/ready-pools/{key}/borrow - 借用 lease
- POST /v1/ready-pools/{key}/return - 归还 lease
- POST /v1/ready-pools/{key}/reconcile - 协调 pool

**WebVNC**：
- POST /v1/webvnc/ticket - 创建 VNC ticket
- POST /v1/webvnc/credential-handoff - 凭据交接
- POST /v1/webvnc/viewer-bootstrap -  viewer bootstrap
- GET /v1/webvnc/status - 查询状态
- POST /v1/webvnc/reset - 重置

**Egress**：
- POST /v1/egress/ticket - 创建 egress ticket
- GET /v1/egress/status - 查询状态

**Admin**：
- GET /v1/admin/leases - 列出所有 lease
- GET /v1/admin/leases/audit - 审计 lease
- POST /v1/admin/leases/{id}/release - 管理员释放 lease
- DELETE /v1/admin/leases/{id} - 管理员删除 lease
- GET /v1/admin/mac-hosts - 列出 Mac 主机
- POST /v1/admin/mac-hosts/allocate - 分配 Mac 主机
- GET /v1/admin/aws-identity - AWS 身份信息

---

## 2. Azure Provider 实现细节

### 2.1 基本特性

- **Family**: `azure`
- **Kind**: `ProviderKindSSHLease`
- **Targets**: Linux、Windows（Normal 模式）
- **Features**: SSH、CrabboxSync、Cleanup、Desktop、Browser、Code、RunSession
- **Coordinator**: `CoordinatorSupported`
- **ClassDisposition**: `ProviderClassDispositionMapped`

### 2.2 Acquire 流程

```go
func (b *azureLeaseBackend) Acquire(ctx context.Context, req AcquireRequest) (LeaseTarget, error)
```

**核心流程**：
1. 验证 Tailscale 配置（direct 模式需要 auth key）
2. 验证 SSH CIDR
3. 创建 Azure client
4. 生成 lease ID
5. 列出 Crabbox 服务器（`ListCrabboxServers`）
6. 分配 slug（`allocateDirectLeaseSlug`）
7. 确保 SSH key（`ensureTestboxKeyForConfig`）
8. 创建服务器（`CreateServerWithFallback`）
9. 等待 IP（`WaitForServerIP`）
10. 配置 SSH target
11. Bootstrap Windows desktop（如需要）
12. 设置标签（`SetTags`）
13. 认领 lease（`ClaimLeaseTargetForConfig`）

**回滚机制**：
```go
rollback := true
defer func() {
    if !rollback {
        return
    }
    cleanupCtx, cancel := context.WithTimeout(context.Background(), azureAcquireRollbackTimeout)
    defer cancel()
    client.DeleteServer(cleanupCtx, rollbackCloudID)
}()
```

### 2.3 Resolve 流程

```go
func (b *azureLeaseBackend) Resolve(ctx context.Context, req ResolveRequest) (LeaseTarget, error)
```

**两种标识符**：
1. `crabbox-` 前缀：直接查询 Azure VM by CloudID
2. 其他：列出 owned servers，按 alias 查找

**ReleaseOnly 模式**：
- VM 不存在时，尝试从 local claim 解析
- 支持 `resolveMissingAzureReleaseClaim`

### 2.4 Cleanup 流程

```go
func (b *azureLeaseBackend) Cleanup(ctx context.Context, req CleanupRequest) error
```

**核心流程**：
1. 列出所有 Crabbox 服务器
2. 过滤非 Crabbox 管理的服务器
3. 检查是否应删除（`ShouldCleanupServer`）
4. 验证 exact claim
5. 重新读取 live VM
6. 准备清理（`PrepareCleanupServer`）
7. 删除服务器（`DeleteCleanupServer`）
8. 清理 local claim

**恢复机制**：
```go
func (b *azureLeaseBackend) resumeAzureCleanupClaims(ctx context.Context, client azureClient, seen map[string]bool, now time.Time, dryRun bool) error
```
- 遍历 local claims
- 筛选有 cleanup binding 的 claims
- 重新尝试删除

### 2.5 Azure Checkpoint

**能力声明**：
```go
func (Provider) NativeCheckpointCapability(req core.NativeCheckpointRequest) (core.NativeCheckpointCapability, bool)
```

**策略矩阵**：
- Windows Normal：仅支持 OS Disk Snapshot（`CheckpointKindAzureOS`，Direct）
- Linux + 无 Coordinator：不支持
- Linux + Coordinator + Image 策略：返回 Managed Image（CreateUnsupported）
- Linux + Coordinator + Disk Snapshot 策略：返回 OS Disk Snapshot

**Fork 配置**：
```go
func (Provider) ApplyNativeCheckpointForkConfig(req core.NativeCheckpointForkRequest) error
```
- `CheckpointKindAzure`：设置 `cfg.AzureImage`
- `CheckpointKindAzureOS`：设置 `cfg.AzureSnapshot`
- 从 resource ID 解析 resource group 和 subscription

---

## 3. GCP Provider 实现细节

### 3.1 基本特性

- **Family**: `gcp`
- **Kind**: `ProviderKindSSHLease`
- **Targets**: Linux
- **Features**: SSH、CrabboxSync、Cleanup、Desktop、Browser、Code
- **Coordinator**: `CoordinatorSupported`（必须）
- **ClassDisposition**: `ProviderClassDispositionMapped`

### 3.2 Checkpoint 能力

**能力声明**：
```go
func (Provider) NativeCheckpointCapability(req core.NativeCheckpointRequest) (core.NativeCheckpointCapability, bool)
```

**限制**：
- 仅支持 Linux
- 必须配置 Coordinator
- 必须提供 CloudID

**策略决策**：
- `image` 策略：`CheckpointKindGCP`（Machine Image）
- `disk-snapshot` 策略：`CheckpointKindGCPDisk`（Disk Snapshot）

### 3.3 Fork 配置

```go
func (Provider) ApplyNativeCheckpointForkConfig(req core.NativeCheckpointForkRequest) error
```

- `CheckpointKindGCP`：设置 `cfg.GCPMachineImage`
- `CheckpointKindGCPDisk`：设置 `cfg.GCPSnapshot`
- 从 resource ID 解析 zone 和 project

---

## 4. Provider Checkpoint 策略对比

| Provider | OS 支持 | 策略 | 快照类型 | 直接/协调器 | 限制 |
|----------|---------|------|---------|------------|------|
| AWS | Linux/macOS/Windows | image | AMI | 直接（无 Coordinator）/ 协调器 | Windows 仅 AMI；Linux 无 Coordinator 仅 AMI |
| AWS | Linux/macOS | disk-snapshot | EBS Snapshot | 协调器 | 需要 Coordinator |
| Azure | Windows | disk-snapshot | OS Disk Snapshot | 直接 | 必须 deallocated |
| Azure | Linux | image | Managed Image | 协调器 | 需要 stopped VM |
| Azure | Linux | disk-snapshot | OS Disk Snapshot | 协调器 | - |
| GCP | Linux | image | Machine Image | 协调器 | 必须配置 Coordinator |
| GCP | Linux | disk-snapshot | Disk Snapshot | 协调器 | - |
| Hetzner | Linux | disk-snapshot | Snapshot | 协调器 | - |
| Parallels | macOS/Windows | disk-snapshot | Snapshot | 直接 | 必须 poweroff |
| LocalContainer | Linux/macOS/Windows | native | Docker commit | 直接 | 仅 Docker runtime |

---

## 5. Coordinator 服务架构

### 5.1 核心职责

Coordinator 是 Crabbox 的**中央大脑**，提供：
1. **Lease 生命周期管理**：创建、注册、释放、续期
2. **Image 生命周期管理**：创建、查询、提升、删除
3. **Run 编排**：创建 run、记录事件、收集结果
4. **Ready Pool**：预热池管理、借用/归还、协调
5. **WebVNC**：浏览器 VNC 访问
6. **Egress**：出口网络管理
7. **Marketplace**：配额、报价、结算

### 5.2 数据模型

**Lease**：
```go
type CoordinatorLease struct {
    ID                    string
    Slug                  string
    Provider              string
    TargetOS              string
    Architecture          string
    WindowsMode           string
    Desktop               bool
    Browser               bool
    Code                  bool
    Tailscale             *TailscaleMetadata
    Region                string
    Owner                 string
    Org                   string
    Share                 *CoordinatorShare
    Profile               string
    Class                 string
    Pond                  string
    ExposedPorts          []string
    ServerType            string
    HostID                string
    Market                string
    ProvisioningAttempts  []ProvisioningAttempt
    Image                 *CoordinatorLeaseImage
    ProvisioningTiming    *CoordinatorProvisioningTiming
    CapacityHints         []CapacityHint
    ServerID              int64
    CloudID               string
    ServerName            string
    Host                  string
    SSHUser               string
    SSHPort               string
    SSHHostKey            string
    SSHFallbackPorts      []string
    WorkRoot              string
    Keep                  bool
    State                 string
    TTLSeconds            int
    IdleTimeoutSeconds    int
    CreatedAt             string
    UpdatedAt             string
    LastTouchedAt         string
    ExpiresAt             string
    Telemetry             *LeaseTelemetry
    CleanupAttempts       int
    CleanupError          string
    ReleaseDeletesServer  *bool
    FailureError          string
    ProviderMetadata      map[string]any
}
```

**Image**：
```go
type CoordinatorImage struct {
    ID                   string
    Name                 string
    State                string
    Provider             string
    Kind                 string
    Region               string
    AccountID            string
    Project              string
    ResourceID           string
    SnapshotIDs          []string
    Direct               bool
    Target               string
    OSImage              string
    WindowsMode          string
    ServerType           string
    Architecture         string
    PromotedAt           string
    FastSnapshotRestores []CoordinatorFastSnapshotRestore
    Capabilities         *imageCapabilities
    CatalogOnly          bool
    VariantSelectors     *imageVariantSelectors
}
```

**Ready Pool Entry**：
```go
type CoordinatorReadyPoolEntry struct {
    Key               string
    LeaseID           string
    State             string
    Owner             string
    Org               string
    Repo              string
    Ref               string
    Commit            string
    Fingerprint       string
    CompatibilityKey  string
    Identity          *CoordinatorReadyPoolIdentityV1
    Image             string
    Provider          string
    TargetOS          string
    Class             string
    ServerType        string
    SSHHost           string
    SSHUser           string
    SSHPort           string
    WorkRoot          string
    BorrowedBy        string
    BorrowedAt        string
    BorrowHeartbeatAt string
    BorrowExpiresAt   string
    BorrowToken       string
    LastReadyAt       string
    LastUsedAt        string
    LastResult        string
    FailureCount      int
    CreatedAt         string
    UpdatedAt         string
    ExpiresAt         string
}
```

### 5.3 认证模型

**Token 认证**：
- 支持静态 token（`CRABBOX_COORD_TOKEN`）
- 支持动态 token 命令（`CRABBOX_COORD_TOKEN_COMMAND`）

**Access 控制**：
```go
type AccessConfig struct {
    // ...
}
```

**GitHub OAuth**：
- `PollGitHubLogin`：轮询 GitHub OAuth 登录状态
- 返回 token、owner、org

**AWS Identity**：
- `AdminAWSIdentity`：查询当前 AWS 身份
- 返回 account、ARN、userID、region、policy target

### 5.4 限流与配额

**Usage**：
```go
type CoordinatorUsageSummary struct {
    Month          string
    Scope          string
    Owner          string
    Org            string
    Leases         int
    ActiveLeases   int
    RuntimeSeconds int64
    EstimatedUSD   float64
    ReservedUSD    float64
    ByOwner        []CoordinatorUsageGroup
    ByOrg          []CoordinatorUsageGroup
    ByProvider     []CoordinatorUsageGroup
    ByServerType   []CoordinatorUsageGroup
}
```

**Limits**：
```go
type CoordinatorCostLimits struct {
    MaxActiveLeases                 int
    MaxActiveLeasesPerOwner         int
    MaxActiveLeasesPerOrg           int
    CapacityAdminOwners             []string
    MaxActiveLeasesPerCapacityAdmin int
    MaxMonthlyUSD                   float64
    MaxMonthlyUSDPerOwner           float64
    MaxMonthlyUSDPerOrg             float64
}
```

### 5.5 Marketplace

**状态**：
```go
type CoordinatorMarketplaceStatus struct {
    Enabled                 bool
    Mode                    string
    Currency                string
    CreditUnit              string
    RequireCreditsForLeases bool
    SupportedProviders      []string
    Features                CoordinatorMarketplaceFeatures
    Settlement              CoordinatorMarketplaceSettlement
    DecisionsRequired       []string
}
```

**Features**：
- Quotes：报价
- Bidding：竞价
- Payments：支付
- CreditLedger：信用账本
- LeaseEnforcement：租约执行

**Quote**：
```go
type CoordinatorMarketplaceQuote struct {
    ID          string
    Mode        string
    Currency    string
    CreditUnit  string
    Strategy    string
    TTLSeconds  int
    Candidates  []CoordinatorMarketplaceQuoteCandidate
    Selected    *CoordinatorMarketplaceQuoteCandidate
    RoutingPlan []CoordinatorMarketplaceRouteTier
    Warnings    []string
}
```

**Route Tier**：
```go
type CoordinatorMarketplaceRouteTier struct {
    Priority int
    Active   bool
    Members  []CoordinatorMarketplaceRouteTierMember
}

type CoordinatorMarketplaceRouteTierMember struct {
    Provider   string
    RouteKey   string
    Weight     float64
    RouteShare float64
}
```

---

## 6. 总结

### 6.1 Coordinator 架构价值

Coordinator 是 Crabbox 的**中央控制平面**，提供了：
1. **统一 API**：屏蔽不同 provider 的差异
2. **原生快照管理**：通过 CreateImage/WaitForImage 统一管理快照生命周期
3. **Ready Pool**：预热池管理，支持 typed identity 和 cache compatibility
4. **Marketplace**：多租户配额、报价、结算
5. **WebVNC/Egress**：安全的远程访问

### 6.2 Provider 实现模式

| 模式 | 说明 | 代表 Provider |
|------|------|---------------|
| Direct SSH | 直接调用云 API，CLI 管理 | AWS、Azure、GCP、Hetzner、Parallels |
| Delegated Run | 通过 provider API 执行 | Cloudflare、Lambda |
| Service Control | 本地服务管理 | CUA |
| Container | 本地容器 runtime | LocalContainer |

### 6.3 与 OpenClaw 的集成点

- **Fleet worker**：Coordinator 管理 worker 生命周期
- **Crabbox CLI**：通过 CoordinatorClient 调用 API
- **Ready Pool**：prewarm 预热 lease 注册到 pool
- **WebVNC**：OpenClaw Control UI 通过 Coordinator 访问远程桌面

### 6.4 未深钻方向

1. **Coordinator 服务端实现**：本次仅分析客户端 API，服务端实现（Go/TS）未涉及
2. **Marketplace 结算协议**：payment provider、ledger、settlement 细节
3. **Fast Snapshot Restore**：AWS FSR 的自动化和成本优化
4. **Variant Selectors**：catalog-only image 的变体选择机制
5. **Mac Host 分配**：dedicated host 的配额、分配、释放策略
6. **Tailscale 集成**：lease 级别的 Tailscale 配置和网络隔离
7. **Pond/Mesh**：多租户网络隔离的 Coordinator 支持
