---
title: GCP provider实现细节深挖
summary: 对 Crabbox CLI 中 GCP provider 的完整实现分析，包含架构、class profiles、生命周期、rollback机制等核心细节。
type: 报告
status: 有效
updated: 2026-08-30
---

# GCP provider实现细节深挖

## 一、架构概览

```go
func (Provider) Spec() core.ProviderSpec {
    return core.ProviderSpec{
        Name:   "gcp",
        Family: "gcp",
        Kind:   core.ProviderKindSSHLease,
        Targets: []core.TargetSpec{
            {OS: core.TargetLinux},  // 仅 Linux
        },
        Features: core.FeatureSet{
            core.FeatureSSH, core.FeatureCrabboxSync, core.FeatureCleanup,
            core.FeatureTailscale,
        },
        Coordinator: core.CoordinatorSupported,
    }
}
```

**关键特性**：
- **仅 Linux**：无 Windows/macOS 支持
- **Tailscale 支持**：direct provider 支持完整 Tailscale
- **Coordinator 支持**：支持 brokered 模式
- **无 Desktop/Browser/Code**：仅基础 SSH + Sync + Cleanup

---

## 二、Class Profiles

### 2.1 内存/CPU 比率规则

```go
var memoryQuarterGBPerVCPU = map[string]int{
    "c4-standard":  15,
    "c3-standard":  16,
    "n2-standard":  16,
    "n2d-standard": 16,
}
```

GCP 的 class profiles 基于 **机器系列的内存/CPU 比率**动态计算：

| 系列 | GiB/vCPU | 说明 |
|------|----------|------|
| c4-standard | 15 | C4 通用型 |
| c3-standard | 16 | C3 计算优化型 |
| n2-standard | 16 | N2 平衡型 |
| n2d-standard | 16 | N2D AMD 型 |

### 2.2 Class 映射

| Class | 典型 Machine Type | vCPU | Memory |
|-------|------------------|------|--------|
| tiny | e2-small | 2 | 4 GB |
| small | e2-medium | 2 | 8 GB |
| standard | n2-standard-4 | 4 | 16 GB |
| fast | n2-standard-8 | 8 | 32 GB |
| large | n2-standard-16 | 16 | 64 GB |
| beast | n2-standard-32 | 32 | 128 GB |

---

## 三、租约生命周期

### 3.1 Acquire

```go
func (b *gcpLeaseBackend) acquireOnce(ctx, keep, requestedSlug) (LeaseTarget, error) {
    // 1. 验证 Tailscale（direct 模式需要 auth key）
    // 2. 创建 GCP client
    // 3. 分配 lease ID + slug
    // 4. 生成 SSH key
    // 5. CreateServerWithFallback（含 class fallback）
    // 6. 等待 IP 分配
    // 7. SSH 就绪检查
    // 8. 设置 labels（state=ready）
    // 回滚：30 秒超时删除已创建的 VM
}
```

**回滚机制**：
```go
defer func() {
    if !rollback || strings.TrimSpace(rollbackCloudID) == "" {
        return
    }
    cleanupCtx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
    defer cancel()
    if err := cleanupClient.DeleteServer(cleanupCtx, rollbackCloudID); err != nil {
        fmt.Fprintf(b.RT.Stderr, "warning: cleanup gcp server %s: %v\n", ...)
    }
}()
```

### 3.2 Resolve

```go
func (b *gcpLeaseBackend) Resolve(ctx, req) (LeaseTarget, error) {
    if strings.HasPrefix(req.ID, "crabbox-") {
        // 直接按 CloudID 查询
        server, err := client.GetServer(ctx, req.ID)
        if isCrabboxGCPLease(server) {
            return LeaseTarget{Server: server, ...}
        }
    }
    // 按 alias 查询
    servers := client.ListCrabboxServers(ctx)
    server, leaseID := findServerByAlias(servers, req.ID)
}
```

### 3.3 Release

```go
func (b *gcpLeaseBackend) ReleaseLease(ctx, req) error {
    // 1. 验证 exact claim（CloudID、NumericID、zone、provider_key）
    // 2. 删除 VM
    // 3. 清理 claim
}
```

### 3.4 Cleanup

```go
func (b *gcpLeaseBackend) Cleanup(ctx, req) error {
    // 1. 列出所有 Crabbox 服务器
    // 2. 过滤 owned + stale
    // 3. 验证 live server 与 claim 一致性
    // 4. 删除服务器
}
```

---

## 四、Claim 验证

```go
func (Provider) PrepareLeaseClaimEndpoint(existing core.LeaseClaim, provider, slug string, server core.Server, allowProviderMetadata bool) (core.Server, error) {
    // 验证 CloudID、NumericID、zone、provider_key
    // 防止重写为不匹配的 lease
}
```

**验证字段**：
- `CloudID`：实例名称
- `CloudNumericID`：实例数字 ID
- `Labels["zone"]`：可用区
- `Labels["provider_key"]`：SSH key 名称

---

## 五、配置选项

| Flag | 说明 |
|------|------|
| `--gcp-project` | GCP 项目 ID |
| `--gcp-zone` | 可用区（如 `europe-west2-a`） |
| `--gcp-network` | VPC 网络（默认 `default`） |
| `--gcp-tags` | 实例标签 |
| `--gcp-root-gb` | 根磁盘大小（默认 400GB） |

---

## 六、安全设计

### 6.1 SSH Key 管理

- 使用 `ensureTestboxKeyForConfig` 生成专用 SSH key
- Key 存储在 `~/.ssh/crabbox-*`
- 通过 `providerKeyForLease` 生成 GCP 侧 key 名称

### 6.2 Ownership 验证

```go
func isCrabboxGCPLease(server Server) bool {
    return server.Labels["crabbox"] == "true" &&
        server.Labels["created_by"] == "crabbox" &&
        server.Labels["provider"] == "gcp" &&
        core.IsCanonicalLeaseID(server.Labels["lease"]) &&
        strings.TrimSpace(server.Labels["slug"]) != ""
}
```

### 6.3 回滚保护

- Acquire 失败时 30 秒内删除已创建的 VM
- 防止资源泄漏

---

## 七、与 Azure/Hetzner 对比

| 维度 | GCP | Azure | Hetzner |
|------|-----|-------|---------|
| OS | Linux only | Linux + Windows | Linux only |
| Tailscale | ✅ | ✅ | ✅ |
| Checkpoint | ❌ | ✅ | ✅ |
| Class Profiles | 动态内存比 | 固定机型表 | 固定机型表 |
| Rollback | 30s 超时 | 20min 超时 | Defer 回滚 |
| Labels | zone/provider_key | CloudID/ImmutableID | lease/slug/crabbox |

---

## 八、可二次开发点

| 方向 | 说明 |
|------|------|
| **Windows 支持** | 扩展 `Targets` 添加 Windows |
| **Checkpoint 支持** | 实现 GCP Image/Snapshot checkpoint |
| **GPU 类** | 添加 A3/G2 机器系列 |
| **Preemptible** | 支持 Spot VM（低价抢占式） |
| **Network Tier** | 扩展网络配置（VPC、子网、防火墙） |
