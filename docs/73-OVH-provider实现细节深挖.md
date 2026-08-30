---
title: OVH provider实现细节深挖
summary: 对 Crabbox CLI 中 OVH provider 的完整实现分析，包含架构、class profiles、生命周期、ambiguous create recovery、SSH key管理等核心细节。
type: 报告
status: 有效
updated: 2026-08-30
---

# OVH provider实现细节深挖

## 一、架构概览

```go
func (Provider) Spec() core.ProviderSpec {
    return core.ProviderSpec{
        Name:             "ovh",
        Family:           "ovh",
        Kind:             core.ProviderKindSSHLease,
        Targets:          []core.TargetSpec{{OS: core.TargetLinux}},
        Features:         core.FeatureSet{core.FeatureSSH, core.FeatureCrabboxSync, core.FeatureCleanup, core.FeatureTailscale},
        Coordinator:      core.CoordinatorNever,
        ClassDisposition: core.ProviderClassDispositionMapped,
    }
}
```

**关键特性**：
- **仅 Linux**：无 Windows/macOS 支持
- **Tailscale 支持**：direct provider 支持完整 Tailscale
- **Coordinator 不支持**：`CoordinatorNever`，仅 direct 模式
- **无 Desktop/Browser/Code**：仅基础 SSH + Sync + Cleanup
- **项目级隔离**：基于 OVHcloud Public Cloud project ID 隔离
- **Ambiguous Create Recovery**：具备实例和 SSH key 的创建不确定性恢复机制

---

## 二、Class Profiles

### 2.1 类定义

```go
var classProfiles = core.UniformLinuxAMD64ClassProfiles(core.ProviderClassMachine{Type: "b3-8"})
```

使用 `UniformLinuxAMD64ClassProfiles` 生成标准化的 Linux AMD64 类配置，默认机型为 `b3-8`。

### 2.2 Class 映射

| Class | 典型 Flavor | 说明 |
|-------|-------------|------|
| tiny | b3-8 | 入门级（8GB RAM） |
| small | b3-16 | 基础级（16GB RAM） |
| standard | b3-32 | 标准级（32GB RAM） |
| fast | b3-64 | 计算优化（64GB RAM） |
| large | b3-128 | 大内存（128GB RAM） |
| beast | b3-256 | 超大规格（256GB RAM） |

---

## 三、配置选项

| Flag | 说明 |
|------|------|
| `--ovh-endpoint` | API endpoint（默认 `https://api.us.ovhcloud.com/1.0`） |
| `--ovh-project-id` | Public Cloud 项目 ID（必需） |
| `--ovh-region` | 区域（如 `us-east`） |
| `--ovh-image` | 镜像（默认 `Ubuntu 24.04`） |
| `--ovh-flavor` | 机型（默认 `b3-8`） |

### 3.1 环境变量

| 变量 | 说明 |
|------|------|
| `OVH_APPLICATION_KEY` | OVH API Application Key |
| `OVH_APPLICATION_SECRET` | OVH API Application Secret |
| `OVH_CONSUMER_KEY` | OVH API Consumer Key |

### 3.2 Endpoint 别名

```go
func normalizeEndpointAlias(endpoint string) string {
    switch strings.ToLower(strings.TrimSpace(endpoint)) {
    case "":
        return "https://api.us.ovhcloud.com/1.0"
    case "ovh-us":
        return "https://api.us.ovhcloud.com/1.0"
    case "ovh-ca":
        return "https://ca.api.ovh.com/1.0"
    case "ovh-eu":
        return "https://eu.api.ovh.com/1.0"
    }
}
```

---

## 四、租约生命周期

### 4.1 Acquire

```go
func (b *Backend) acquireOnce(ctx context.Context, req core.AcquireRequest) (core.LeaseTarget, error) {
    // 1. 解析配置（Project ID、Region、Image、Flavor）
    // 2. 验证仅 Linux、Tailscale auth key
    // 3. 创建 OVH client
    // 4. 获取 flavor/image 详细信息
    // 5. 列出项目内所有实例
    // 6. 过滤 owned + claimed
    // 7. 分配 lease ID + slug
    // 8. 生成 SSH key
    // 9. 创建 SSH key（OVHcloud 侧）
    // 10. 创建实例
    // 11. 等待 IP 分配（5 分钟超时）
    // 12. SSH 就绪检查
    // 13. 持久化 claim
    // 回滚：2 分钟超时删除实例 + SSH key
}
```

**Ambiguous Create Recovery**：
```go
func isDeterminateCreateError(err error) bool {
    var apiErr *APIError
    if !errors.As(err, &apiErr) {
        return false
    }
    switch apiErr.Status {
    case http.StatusRequestTimeout, http.StatusConflict, http.StatusTooEarly, http.StatusTooManyRequests:
        return false
    default:
        return apiErr.Status >= 400 && apiErr.Status < 500
    }
}
```

当创建返回非 4xx 错误或 5xx 错误时，视为"模糊创建"：
- 持久化 recovery claim（`recovery=ambiguous-create` 或 `recovery=ambiguous-key-create`）
- 保留 SSH 凭证供后续恢复
- 不立即回滚，等待 2 分钟 grace period

**回滚机制**：
```go
func (b *Backend) rollbackOVHAcquire(client API, projectID, instanceID, keyID string, keyCreated bool) error {
    timeout := b.rollbackTimeout  // 默认 2 分钟
    interval := b.rollbackInterval  // 默认 2 秒
    ctx, cancel := context.WithTimeout(context.Background(), timeout)
    defer cancel()
    if instanceID != "" {
        retryOVHDelete(ctx, interval, "instance "+instanceID, ...)
    }
    if keyCreated && keyID != "" {
        retryOVHDelete(ctx, interval, "SSH key "+keyID, ...)
    }
}
```

支持带重试的删除操作，处理 OVH 控制面的 transient 错误。

### 4.2 Resolve

```go
func (b *Backend) Resolve(ctx context.Context, req core.ResolveRequest) (core.LeaseTarget, error) {
    // 1. 列出项目内所有实例
    // 2. 获取 claimed live servers
    // 3. 按 CloudID 查找
    // 4. 按 alias 查找
    // 5. 验证 claim identity
    // 6. 验证 project 一致性
    // 7. 支持 claim-only recovery
}
```

**Project 验证**：
```go
func claimMatchesOVHProject(claim core.LeaseClaim, projectID string) bool {
    claimProject := strings.TrimSpace(claim.Labels[ovhProjectLabel])
    return claimProject == "" || projectID == "" || claimProject == projectID
}
```

### 4.3 Release

```go
func (b *Backend) ReleaseLease(ctx context.Context, req core.ReleaseLeaseRequest) error {
    return b.deleteServer(ctx, b.Cfg, req.Lease.Server)
}
```

**删除流程**：
1. 验证 ownership
2. 获取 live instance
3. 读取 lease claim
4. 验证 claim
5. 删除实例
6. 删除 SSH key（如果 owned）
7. 清理 claim

### 4.4 Cleanup

```go
func (b *Backend) Cleanup(ctx context.Context, req core.CleanupRequest) error {
    // 1. 列出项目内所有实例
    // 2. 列出所有 lease claims
    // 3. 匹配 claim 与实例
    // 4. 判断是否应该删除（state=cleanup 或 TTL/idle timeout 过期）
    // 5. 设置 state=cleanup
    // 6. 删除实例 + SSH key
    // 7. 清理 claim
}
```

**清理判断**：
```go
shouldDelete := server.Labels["state"] == "cleanup"
if !shouldDelete {
    shouldDelete, reason = core.ShouldCleanupServer(server, now)
}
```

---

## 五、SSH Key 管理

### 5.1 创建 SSH Key

```go
createdKey, err = client.CreateSSHKey(ctx, cfg.OVH.ProjectID, cfg.ProviderKey, publicKey)
```

使用 `providerKeyForLease` 生成 key 名称：`crabbox-<leaseID>`。

### 5.2 SSH Key 恢复

```go
func (b *Backend) reconcileSSHKey(ctx context.Context, client API, projectID, name, publicKey string) (SSHKey, bool, error) {
    for attempt := 0; attempt < b.effectiveRecoveryPolls(); attempt++ {
        keys, err := client.ListSSHKeys(ctx, projectID)
        key, found, selectErr := selectSSHKey(keys, name, publicKey)
        // ...
    }
}
```

支持 SSH key 的 ambiguous create recovery，通过名称和公钥内容匹配。

### 5.3 Key 清理

```go
if claim.Labels[ovhSSHKeyOwnedLabel] == "true" {
    keyID := strings.TrimSpace(claim.Labels[ovhSSHKeyIDLabel])
    if err := client.DeleteSSHKey(ctx, cfg.OVH.ProjectID, keyID); err != nil && !isOVHNotFound(err) {
        return err
    }
}
```

---

## 六、标签系统

### 6.1 OVH 特有标签

```go
const (
    ovhProjectLabel       = "ovh_project"
    ovhRegionLabel        = "ovh_region"
    ovhSSHKeyIDLabel      = "ovh_ssh_key_id"
    ovhSSHKeyOwnedLabel   = "ovh_ssh_key_owned"
)
```

### 6.2 标签结构

```go
func ovhLeaseLabels(cfg core.Config, leaseID, slug string, keep bool, now time.Time, state string) map[string]string {
    labels := core.DirectLeaseLabels(cfg, leaseID, slug, providerName, "", keep, now)
    labels["state"] = state
    labels[ovhProjectLabel] = cfg.OVH.ProjectID
    labels[ovhRegionLabel] = cfg.OVH.Region
    return labels
}
```

### 6.3 实例标签合并

```go
func mergeInstanceLabels(instance Instance, labels map[string]string) Instance {
    if instance.Labels == nil {
        instance.Labels = map[string]string{}
    }
    for key, value := range labels {
        if strings.TrimSpace(instance.Labels[key]) == "" {
            instance.Labels[key] = value
        }
    }
    return instance
}
```

---

## 七、安全设计

### 7.1 OVH API 签名

```go
func (c *Client) signature(method, fullURL, body, timestamp string) string {
    sum := sha1.Sum([]byte(strings.Join([]string{
        c.applicationSecret,
        c.consumerKey,
        strings.ToUpper(method),
        fullURL,
        body,
        timestamp,
    }, "+")))
    return "$1$" + hex.EncodeToString(sum[:])
}
```

使用 SHA1 签名，包含 Application Secret、Consumer Key、方法、URL、请求体和时间戳。

### 7.2 时间同步

```go
func (c *Client) ensureServerTime(ctx context.Context) error {
    // 缓存服务器时间，计算本地时间偏差
    c.cacheServerTime(serverTimestamp)
}
```

所有 API 请求使用同步后的时间戳，防止重放攻击。

### 7.3 凭证脱敏

```go
func redactSecrets(value string, secrets ...string) string {
    out := strings.ReplaceAll(value, secret, "[redacted]")
    out = regexp.MustCompile(`\$1\$[0-9a-fA-F]{40}`).ReplaceAllString(out, "[redacted-signature]")
    return out
}
```

### 7.4 重定向安全

```go
func secureOVHHTTPClient(source *http.Client, trusted *url.URL) *http.Client {
    client.CheckRedirect = func(req *http.Request, via []*http.Request) error {
        if !sameOVHOrigin(trusted, req.URL) {
            return errOVHCrossOriginRedirect
        }
        if len(via) >= 10 {
            return errOVHRedirectLimit
        }
        return nil
    }
}
```

严格限制重定向只能到同源 OVH 端点，防止 SSRF 攻击。

---

## 八、配置解析

### 8.1 Flavor 验证

```go
func validateFlavor(flavor Flavor) (Flavor, error) {
    if flavor.Available != nil && !*flavor.Available {
        return Flavor{}, core.Exit(2, "ovh flavor %q is unavailable", ...)
    }
    if flavor.Quota != nil && *flavor.Quota <= 0 {
        return Flavor{}, core.Exit(2, "ovh flavor %q has no remaining project quota", ...)
    }
    if osType := strings.ToLower(strings.TrimSpace(flavor.OSType)); osType != "" && osType != "linux" {
        return Flavor{}, core.Exit(2, "ovh flavor %q is for osType=%s, not linux", ...)
    }
    return flavor, nil
}
```

验证 flavor 的可用性、配额和 OS 类型。

### 8.2 Image 验证

```go
func validateImage(image Image, selectedByID bool) (Image, error) {
    if status := strings.ToLower(strings.TrimSpace(image.Status)); status != "" && status != "active" {
        return Image{}, core.Exit(2, "ovh image %q has status=%s", ...)
    }
    if imageType := strings.ToLower(strings.TrimSpace(image.Type)); imageType != "" && imageType != "linux" {
        return Image{}, core.Exit(2, "ovh image %q has type=%s, not linux", ...)
    }
    if !strings.Contains(imageName, "ubuntu") && !strings.Contains(imageName, "debian") {
        return Image{}, core.Exit(2, "ovh image %q is not a supported Debian or Ubuntu image", ...)
    }
}
```

只支持 Ubuntu 和 Debian 镜像，确保镜像状态为 active。

---

## 九、与 GCP/Linode/Azure/Hetzner 对比

| 维度 | OVH | GCP | Linode | Azure | Hetzner |
|------|-----|-----|--------|-------|---------|
| OS | Linux only | Linux only | Linux only | Linux + Windows | Linux only |
| Tailscale | ✅ | ✅ | ✅ | ✅ | ✅ |
| Coordinator | ❌ | ✅ | ❌ | ✅ | ✅ |
| Class Profiles | Uniform | 动态内存比 | Uniform | 固定机型表 | 固定机型表 |
| Rollback | 2min 重试 | 30s 超时 | 30s 超时 | 20min 超时 | Defer 回滚 |
| Ambiguous Recovery | ✅ | ❌ | ✅ | ✅ | ✅ |
| SSH Key 管理 | ✅ 项目级 | ❌ | ❌ | ❌ | ❌ |
| 项目隔离 | ✅ Project | ❌ | ❌ | ❌ | ❌ |
| 安全签名 | ✅ SHA1 | ❌ | ❌ | ❌ | ❌ |

---

## 十、可二次开发点

| 方向 | 说明 |
|------|------|
| **Windows 支持** | 扩展 `Targets` 添加 Windows |
| **Coordinator 支持** | 实现 `CoordinatorSupported` 以支持 brokered 模式 |
| **Checkpoint 支持** | 实现 OVH Image/Snapshot checkpoint |
| **GPU 类** | 添加 OVH GPU flavor（如 GPU-1080X、GPU-A100） |
| **VPC/私有网络** | 扩展网络配置 |
| **浮动 IP** | 支持保留和绑定浮动 IP |
| **卷存储** | 支持附加额外块存储 |
| **监控集成** | 集成 OVHcloud Metrics/Logs |
