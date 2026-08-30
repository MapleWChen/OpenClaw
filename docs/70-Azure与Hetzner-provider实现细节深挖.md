---
title: Azure与Hetzner provider实现细节深挖
summary: 对 Crabbox CLI 中 Azure 和 Hetzner 两个未精读 provider 的完整实现分析，包含架构、生命周期、快照、清理、class profiles 等核心机制。
type: 报告
status: 有效
updated: 2026-08-30
---

# Azure与Hetzner provider实现细节深挖

## 一、Azure Provider

### 1.1 架构概览

Azure provider 支持两种后端模式：

| 后端模式 | Provider Name | 说明 |
|---------|--------------|------|
| VM | `azure` | 传统 Azure VM |
| Dynamic Sessions | `azure-dynamic-sessions` | Azure Container Instances 风格 |

```go
func (Provider) Spec() core.ProviderSpec {
    return core.ProviderSpec{
        Name:   "azure",
        Family: "azure",
        Kind:   core.ProviderKindSSHLease,
        Targets: []core.TargetSpec{
            {OS: core.TargetLinux},
            {OS: core.TargetWindows, WindowsMode: "normal"},
            {OS: core.TargetWindows, WindowsMode: "wsl2"},
        },
        Features: core.FeatureSet{
            core.FeatureSSH, core.FeatureCrabboxSync, core.FeatureCleanup,
            core.FeatureDesktop, core.FeatureBrowser, core.FeatureCode,
            core.FeatureTailscale,
        },
        Coordinator: core.CoordinatorSupported,
    }
}
```

### 1.2 Class Profiles

Azure 提供 **6 个 class × 3 种架构** 的完整矩阵：

| Class | AMD64 (Dadsv6/Ddsv6) | ARM64 (Dpdsv6/Dpsv6) | Windows |
|-------|----------------------|----------------------|---------|
| tiny | D2ads_v6, D2ds_v6, F2s_v2 | D2pds_v6, D2ps_v6 | D2ads_v6, D2ds_v6, D2as_v6 |
| small | D8ads_v6, D8ds_v6, F8s_v2 | D8pds_v6, D8ps_v6 | D8ads_v6, D8ds_v6, D8as_v6 |
| standard | D32ads_v6, D32ds_v6, F32s_v2 | D32pds_v6, D32ps_v6 | D2ads_v6, D2ds_v6, D2as_v6 |
| fast | D64ads_v6, D64ds_v6, F64s_v2 | D64pds_v6, D64ps_v6 | D4ads_v6, D4ds_v6, D4as_v6 |
| large | D96ads_v6, D96ds_v6, F64s_v2 | D96pds_v6, D96ps_v6 | D8ads_v6, D8ds_v6, D8as_v6 |
| beast | D192ds_v6, D128ds_v6, D96ads_v6 | D96pds_v6, D96ps_v6 | D16ads_v6, D16ds_v6, D8ads_v6 |

**内存规则**：Dadsv6/Ddsv6 系列为 4 GiB/vCPU。

### 1.3 配置选项

| Flag | 说明 |
|------|------|
| `--azure-backend` | vm / dynamic-sessions |
| `--azure-os-disk` | managed / ephemeral / ephemeral-preview / auto |
| `--azure-snapshot-sku` | 快照存储 SKU |
| `--azure-os-disk-sku` | 托管 OS 磁盘 SKU |

### 1.4 租约生命周期

#### 1.4.1 Acquire

```go
func (b *azureLeaseBackend) acquireOnce(ctx, keep, requestedSlug) (LeaseTarget, error) {
    // 1. 验证 Tailscale 配置（direct 模式需要 auth key）
    // 2. 创建 Azure client
    // 3. 分配 lease ID 和 slug
    // 4. 生成 SSH key
    // 5. CreateServerWithFallback（含 class fallback）
    // 6. 等待 IP 分配
    // 7. 设置 tags（state=ready）
    // 8. Claim lease
    // 回滚：失败时删除已创建的 VM
}
```

#### 1.4.2 Resolve

```go
func (b *azureLeaseBackend) Resolve(ctx, req) (LeaseTarget, error) {
    if strings.HasPrefix(req.ID, "crabbox-") {
        // 直接按 CloudID 查询
        server, err := client.GetServer(ctx, req.ID)
        return LeaseTarget{Server: server, SSH: sshTargetFromConfig(...), LeaseID: ...}
    }
    // 按 alias 查询
    servers := client.ListCrabboxServers(ctx)
    server, leaseID := findServerByAlias(servers, req.ID)
}
```

#### 1.4.3 Release

```go
func (b *azureLeaseBackend) ReleaseLease(ctx, req) error {
    // 1. 验证 exact claim
    // 2. PrepareOwnedServer（去标签化）
    // 3. DeleteOwnedServer
    // 4. 清理 local claim 和 SSH key
}
```

#### 1.4.4 Cleanup

```go
func (b *azureLeaseBackend) Cleanup(ctx, req) error {
    // 1. 列出所有 Crabbox 服务器
    // 2. 过滤 owned + stale 的服务器
    // 3. 验证 live server 与 claim 一致性
    // 4. PrepareCleanupServer + DeleteCleanupServer
    // 5. 恢复未完成的 claim（resumeAzureCleanupClaims）
}
```

**关键设计**：
- **Exact Claim 验证**：每次操作前验证 VM 的 CloudID、ImmutableID、provider_key 与 local claim 完全匹配
- **Resume 机制**：Cleanup 中断后，下次运行会从 `HasAzureCleanupBinding` 的 claim 恢复

### 1.5 Checkpoint 支持

```go
func (Provider) NativeCheckpointCapability(req) (NativeCheckpointCapability, bool) {
    if targetOS == core.TargetWindows && strategy == image {
        return {}, false  // Windows 不支持 image 策略
    }
    if strategy == core.CheckpointStrategyImage {
        return {Kind: core.CheckpointKindAzure, CreateUnsupported: "..."}
    }
    return {Kind: core.CheckpointKindAzureOS}, true
}
```

| Checkpoint Kind | 适用场景 | 说明 |
|----------------|---------|------|
| `CheckpointKindAzure` | Linux | Managed Image（需停止/ generalize） |
| `CheckpointKindAzureOS` | Linux + Windows | OS Disk Snapshot |

---

## 二、Hetzner Provider

### 2.1 架构概览

```go
func (Provider) Spec() core.ProviderSpec {
    return core.ProviderSpec{
        Name:     "hetzner",
        Family:   "hetzner",
        Kind:     core.ProviderKindSSHLease,
        Targets:  []core.TargetSpec{{OS: core.TargetLinux}},
        Features: core.FeatureSet{
            core.FeatureSSH, core.FeatureCrabboxSync, core.FeatureCleanup,
            core.FeatureDesktop, core.FeatureBrowser, core.FeatureCode,
            core.FeatureTailscale, core.FeatureCheckpoint, core.FeatureFork,
            core.FeatureSnapshot,
        },
        Coordinator: core.CoordinatorSupported,
    }
}
```

**关键差异**：
- **仅 Linux**：无 Windows 支持
- **Checkpoint 完整**：支持 snapshot + fork
- **Tailscale 支持**：direct provider 支持完整 Tailscale

### 2.2 Server Shapes

Hetzner Cloud General Purpose (ccx 系列)：

| Shape | vCPU | Memory |
|-------|------|--------|
| ccx13 | 2 | 8 GB |
| ccx23 | 4 | 16 GB |
| ccx33 | 8 | 32 GB |
| ccx43 | 16 | 64 GB |
| ccx53 | 32 | 128 GB |
| ccx63 | 48 | 192 GB |

### 2.3 Class Profiles

| Class | 候选 Shapes |
|-------|------------|
| tiny | ccx13, cpx22, cx23 |
| small | ccx23, cpx32, cx33 |
| standard | ccx33, cpx62, cx53 |
| fast | ccx43, cpx62, cx53 |
| large | ccx53, ccx43, cpx62, cx53 |
| beast | ccx63, ccx53, ccx43, cpx62, cx53 |

### 2.4 租约生命周期

#### 2.4.1 Acquire

```go
func (b *hetznerLeaseBackend) acquireOnce(ctx, keep, requestedSlug) (LeaseTarget, error) {
    // 1. 验证 Tailscale（direct 模式需要 auth key）
    // 2. 创建 Hetzner client
    // 3. 分配 lease ID + slug
    // 4. 生成/确保 SSH key（Hetzner 侧）
    // 5. CreateServerWithFallback
    // 6. 等待公网 IP
    // 7. SSH 就绪检查
    // 8. 设置 labels（state=ready）
    // 回滚：删除 server + SSH key
}
```

**回滚机制**：
```go
defer func() {
    if err == nil || committed { return }
    rollbackHetznerAcquire(client, rollbackServer, rollbackServerCreated, rollbackKey, rollbackKeyCreated)
}()
```

#### 2.4.2 Resolve

```go
func (b *hetznerLeaseBackend) Resolve(ctx, req) (LeaseTarget, error) {
    if serverID, ok := parseServerID(req.ID); ok {
        // 直接按 ID 查询
        server := client.GetServer(ctx, serverID)
        return LeaseTarget{...}
    }
    // 按 alias 查询
    servers := client.ListCrabboxServers(ctx)
    owned := ownedHetznerServers(servers)
    server, leaseID := findServerByAlias(owned, req.ID)
}
```

#### 2.4.3 Release

```go
func (b *hetznerLeaseBackend) ReleaseLease(ctx, req) error {
    // 1. 验证 ownership（crabbox=true, provider=hetzner, lease=<id>）
    // 2. 删除 SSH key
    // 3. 删除 server
    // 4. 清理 claim
}
```

**Ownership 验证**：
```go
func validateHetznerServerOwnership(server Server, allowLegacy bool) error {
    return server.Labels != nil &&
        server.Labels["crabbox"] == "true" &&
        server.Labels["created_by"] == "crabbox" &&
        server.Labels["provider"] == "hetzner" &&
        core.IsCanonicalLeaseID(server.Labels["lease"]) &&
        strings.TrimSpace(server.Labels["slug"]) != ""
}
```

#### 2.4.4 Cleanup

```go
func (b *hetznerLeaseBackend) Cleanup(ctx, req) error {
    servers := client.ListCrabboxServers(ctx)
    for _, server := range servers {
        if !validateHetznerServerOwnership(server, false) { continue }
        if !core.ShouldCleanupServer(server, now) { continue }
        if !requireExactHetznerClaim(server, server.Labels["lease"]) { continue }
        deleteClaimedHetznerServer(ctx, client, server, claim)
    }
}
```

### 2.5 Checkpoint 支持

```go
func (Provider) NativeCheckpointCapability(req) (NativeCheckpointCapability, bool) {
    if req.Config.Coordinator != "" || targetOS != core.TargetLinux {
        return {}, false
    }
    return core.NativeCheckpointCapability{
        Kind:     core.CheckpointKindHetzner,
        Direct:   true,
    }, true
}
```

**限制**：
- 仅 Linux
- 不支持 `--strategy image`（Hetzner 仅支持 project snapshots）
- 需要 server ID 为有效整数
- 要求 architecture metadata 匹配

---

## 三、Azure vs Hetzner 对比

| 维度 | Azure | Hetzner |
|------|-------|---------|
| **OS 支持** | Linux + Windows (normal + WSL2) | Linux only |
| **Tailscale** | ✅ | ✅ |
| **Checkpoint** | Azure OS Snapshot | Project Snapshot |
| **Checkpoint Kind** | `CheckpointKindAzure` / `CheckpointKindAzureOS` | `CheckpointKindHetzner` |
| **Dynamic Backend** | `azure-dynamic-sessions` | ❌ |
| **Class 数量** | 6 class × 3 arch × 3 target = 54 profiles | 6 class × 1 arch = 6 profiles |
| **SSH Key 管理** | Azure 平台管理 | Hetzner API 管理 |
| **Cleanup 策略** | PrepareOwnedServer / PrepareCleanupServer | 直接删除 |
| **Rollback** | 20 分钟超时 | Defer 回滚 |
| **Provider Kind** | SSHLease | SSHLease |

---

## 四、关键设计模式

### 4.1 DirectSSHBackend

Azure 和 Hetzner 都继承 `shared.DirectSSHBackend`：

```go
type azureLeaseBackend struct {
    shared.DirectSSHBackend
}
type hetznerLeaseBackend struct {
    shared.DirectSSHBackend
    acquired sync.Map
}
```

提供的基础功能：
- `Touch`（租约续期）
- `List`（列出服务器）
- `Doctor`（健康检查）

### 4.2 Acquire 重试

```go
func (b *azureLeaseBackend) Acquire(ctx, req) (LeaseTarget, error) {
    return acquireAttemptsRetry(b.RT, req.Keep, func() (LeaseTarget, error) {
        return b.acquireOnce(ctx, req.Keep, req.RequestedSlug)
    })
}
```

### 4.3 Claim 精确匹配

```go
func requireExactAzureClaim(server Server, leaseID, scope string) (LeaseClaim, error) {
    claim, exists, err := core.ResolveLeaseClaimForProvider(leaseID, "azure")
    // 验证 CloudID、ImmutableID、provider_key、lease label
}
```

---

## 五、可二次开发点

| 方向 | 说明 |
|------|------|
| **新增 Azure Backend** | 实现 `azureClient` 接口，扩展 `--azure-backend` |
| **Hetzner Windows 支持** | 扩展 `Targets` 添加 Windows |
| **Snapshot 策略扩展** | Azure 支持 disk-snapshot / image；Hetzner 仅 snapshot |
| **Class Profile 扩展** | 添加 GPU / 高内存 class |
| **Tailscale Egress** | Hetzner 已支持，Azure 可扩展 |
| **Cross-Provider 迁移** | 基于 checkpoint 实现 Azure → Hetzner 迁移 |
