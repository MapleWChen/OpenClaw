---
title: Scaleway provider实现细节深挖
summary: 对 Crabbox CLI 中 Scaleway provider 的完整实现分析，包含架构、class profiles、生命周期、ambiguous create recovery、SDK集成等核心细节。
type: 报告
status: 有效
updated: 2026-08-30
---

# Scaleway provider实现细节深挖

## 一、架构概览

```go
func (Provider) Spec() core.ProviderSpec {
    return core.ProviderSpec{
        Name:             "scaleway",
        Family:           "scaleway",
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
- **SDK 驱动**：使用官方 `scaleway-sdk-go`
- **Ambiguous Create Recovery**：具备实例和 SSH key 的创建不确定性恢复机制

---

## 二、Class Profiles

### 2.1 类定义

```go
var classProfiles = core.UniformLinuxAMD64ClassProfiles(core.ProviderClassMachine{Type: "DEV1-S"})
```

使用 `UniformLinuxAMD64ClassProfiles` 生成标准化的 Linux AMD64 类配置，默认机型为 `DEV1-S`（1 vCPU / 2GB RAM）。

### 2.2 Class 映射

| Class | 典型 Type | 说明 |
|-------|-----------|------|
| tiny | DEV1-S | 入门级（1 vCPU / 2GB） |
| small | DEV1-M | 基础级（2 vCPU / 4GB） |
| standard | DEV1-L | 标准级（4 vCPU / 8GB） |
| fast | DEV1-XL | 计算优化（8 vCPU / 16GB） |
| large | GP1-XL | GPU 级（可选） |
| beast | GP1-XXL | 超大 GPU |

---

## 三、配置选项

| Flag | 说明 |
|------|------|
| `--scaleway-region` | 区域（默认 `fr-par`） |
| `--scaleway-zone` | 可用区（默认 `fr-par-1`） |
| `--scaleway-image` | 镜像（默认 `ubuntu_noble`） |
| `--scaleway-type` | 机型（默认 `DEV1-S`） |
| `--scaleway-project-id` | 项目 ID |
| `--scaleway-organization-id` | 组织 ID |
| `--scaleway-security-group` | 安全组 ID |
| `--scaleway-ssh-cidrs` | SSH 源 CIDR（暂不支持） |

### 3.1 环境变量

| 变量 | 说明 |
|------|------|
| `SCALEWAY_ACCESS_KEY` | Scaleway Access Key |
| `SCALEWAY_SECRET_KEY` | Scaleway Secret Key |
| `SCALEWAY_PROJECT_ID` | Scaleway Project ID |

### 3.2 安全组限制

```go
if len(cfg.Scaleway.SSHCIDRs) > 0 {
    return core.LeaseTarget{}, core.Exit(2, "provider=scaleway does not yet manage security-group SSH CIDRs; attach a preconfigured scaleway.securityGroup or remove scaleway.sshCIDRs")
}
```

当前版本暂不支持自动管理安全组 CIDR，需预配置。

---

## 四、租约生命周期

### 4.1 Acquire

```go
func (b *Backend) acquireOnce(ctx context.Context, req core.AcquireRequest) (core.LeaseTarget, error) {
    // 1. 验证配置（Region、Zone、Image、Type）
    // 2. 验证仅 Linux、Tailscale auth key
    // 3. 创建 Scaleway client
    // 4. 列出项目内所有服务器
    // 5. 过滤 owned
    // 6. 分配 lease ID + slug
    // 7. 生成 SSH key
    // 8. 创建 IAM SSH key
    // 9. 创建实例
    // 10. 设置 cloud-init user data
    // 11. 启动实例
    // 12. 等待公网 IPv4（5 分钟超时）
    // 13. SSH 就绪检查
    // 14. 更新 tags（state=ready）
    // 回滚：30 秒超时删除实例 + SSH key
}
```

**Ambiguous Create Recovery**：
```go
func isAmbiguousScalewayError(err error) bool {
    if errors.Is(err, context.Canceled) || errors.Is(err, context.DeadlineExceeded) {
        return true
    }
    text := strings.ToLower(err.Error())
    for _, marker := range []string{"eof", "timeout", "timed out", "connection reset", "broken pipe", "transport is closing"} {
        if strings.Contains(text, marker) {
            return true
        }
    }
    return false
}
```

当创建返回网络错误、超时或 EOF 时，视为"模糊创建"：
- 持久化 recovery claim（`recovery=ambiguous-create`）
- 保留 SSH 凭证供后续恢复
- 不立即回滚，等待后续 reconcile

**回滚机制**：
```go
func (b *Backend) rollbackOVHAcquire(...) {
    timeout := b.rollbackTimeout  // 默认 2 分钟
    // 带重试的删除操作
}
```

### 4.2 Resolve

```go
func (b *Backend) Resolve(ctx context.Context, req core.ResolveRequest) (core.LeaseTarget, error) {
    // 1. 列出项目内所有服务器
    // 2. 按 CloudID 查找
    // 3. 按 alias 查找
    // 4. 验证 claim identity
    // 5. 验证 project/zone 一致性
    // 6. 支持 claim-only recovery
}
```

**Provider Identity 验证**：
```go
func (b *Backend) validateProviderIdentity(labels map[string]string, client Client) error {
    if expected := strings.TrimSpace(labels["scaleway_project"]); expected != "" && client.ProjectID() != "" && expected != client.ProjectID() {
        return core.Exit(3, "scaleway project mismatch: current project %s does not match lease project %s", ...)
    }
    if expected := strings.TrimSpace(labels["scaleway_zone"]); expected != "" && client.Zone() != "" && expected != client.Zone() {
        return core.Exit(3, "scaleway zone mismatch: current zone %s does not match lease zone %s", ...)
    }
    return nil
}
```

### 4.3 Release

```go
func (b *Backend) ReleaseLease(ctx context.Context, req core.ReleaseLeaseRequest) error {
    return b.deleteServer(ctx, client, req.Lease.Server)
}
```

**删除流程**：
1. 验证 ownership
2. 读取 lease claim
3. 验证 claim identity
4. 获取 live server
5. 停止服务器（如需要）
6. 删除服务器
7. 删除 SSH key
8. 清理 claim

**停止超时**：
```go
waitCtx, cancel := context.WithTimeout(ctx, 5*time.Minute)
// 轮询等待服务器停止
```

### 4.4 Cleanup

```go
func (b *Backend) Cleanup(ctx context.Context, req core.CleanupRequest) error {
    // 1. 列出项目内所有服务器
    // 2. 过滤 owned
    // 3. 判断是否应该删除（TTL/idle timeout 过期）
    // 4. 清理 claim
    // 5. 删除服务器 + SSH key
}
```

---

## 五、SSH Key 管理

### 5.1 创建 SSH Key

```go
sshKey, err := client.IAM().CreateSSHKey(&iam.CreateSSHKeyRequest{
    Name:      keyName,  // "crabbox-<leaseID>"
    PublicKey: publicKey,
    ProjectID: client.ProjectID(),
}, scw.WithContext(ctx))
```

使用 IAM API 创建项目级 SSH key。

### 5.2 SSH Key 恢复

```go
func (b *Backend) reconcileSSHKey(ctx context.Context, client Client, name, publicKey string) (*iam.SSHKey, error) {
    resp, err := client.IAM().ListSSHKeys(&iam.ListSSHKeysRequest{
        Name:      scw.StringPtr(name),
        ProjectID: scw.StringPtr(client.ProjectID()),
    }, ...)
    // 按名称和公钥内容匹配
}
```

### 5.3 Key 清理

```go
if keyID != "" {
    if err := client.IAM().DeleteSSHKey(&iam.DeleteSSHKeyRequest{SSHKeyID: keyID}, scw.WithContext(ctx)); err != nil && !isScalewayNotFound(err) {
        return err
    }
}
```

---

## 六、标签系统

### 6.1 Scaleway 特有标签

```go
labels["scaleway_project"] = client.ProjectID()
labels["scaleway_organization"] = client.OrganizationID()
labels["scaleway_region"] = client.Region()
labels["scaleway_zone"] = client.Zone()
labels["scaleway_ssh_key_id"] = sshKey.ID
labels["scaleway_ssh_key_name"] = sshKey.Name
```

### 6.2 标签限制

Scaleway 标签长度限制为 50 字符，使用 `replaceCrabboxTags` 函数合并标签：
```go
func replaceCrabboxTags(existing, desired []string) []string {
    tags := append([]string(nil), desired...)
    for _, tag := range existing {
        lower := strings.ToLower(strings.TrimSpace(tag))
        if lower == tagCrabbox || strings.HasPrefix(lower, tagPrefix) {
            continue
        }
        tags = append(tags, tag)
    }
    return normalizeTags(tags)
}
```

---

## 七、安全设计

### 7.1 IAM 认证

使用 Scaleway IAM v1alpha1 API，通过 Access Key + Secret Key + Consumer Key 三重认证。

### 7.2 服务器停止后删除

```go
if state != instance.ServerStateStopped && state != instance.ServerStateStoppedInPlace {
    if _, err := client.Instance().ServerAction(&instance.ServerActionRequest{
        Zone:     zone,
        ServerID: serverID,
        Action:   instance.ServerActionPoweroff,
    }, scw.WithContext(ctx)); err != nil {
        return fmt.Errorf("power off Scaleway server %s before deletion: %w", serverID, err)
    }
    // 等待停止（5 分钟超时）
}
```

防止删除运行中的服务器导致数据丢失。

### 7.3 错误检测

```go
func isScalewayNotFound(err error) bool {
    var notFound *scw.ResourceNotFoundError
    return errors.As(err, &notFound)
}
```

使用 SDK 提供的 `ResourceNotFoundError` 类型判断资源是否存在。

---

## 八、Marketplace 镜像解析

### 8.1 Local Image 查询

```go
func (b *Backend) resolveImage(ctx context.Context, client Client, cfg core.Config) (string, error) {
    local, err := client.Marketplace().GetLocalImageByLabel(&marketplace.GetLocalImageByLabelRequest{
        ImageLabel:     image,
        Zone:           scw.Zone(client.Zone()),
        CommercialType: serverTypeForConfig(cfg),
        Type:           marketplace.LocalImageTypeInstanceLocal,
    }, scw.WithContext(ctx))
    if err == nil && local != nil && local.ID != "" {
        return local.ID, nil
    }
    if strings.Contains(image, "-") || strings.Contains(image, "_") {
        return image, nil
    }
    return "", err
}
```

优先通过 Marketplace API 解析镜像标签，支持直接使用镜像 ID。

---

## 九、与 GCP/Linode/OVH/Azure/Hetzner 对比

| 维度 | Scaleway | GCP | Linode | OVH | Azure | Hetzner |
|------|----------|-----|--------|-----|-------|---------|
| OS | Linux only | Linux only | Linux only | Linux only | Linux + Windows | Linux only |
| Tailscale | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Coordinator | ❌ | ✅ | ❌ | ❌ | ✅ | ✅ |
| Class Profiles | Uniform | 动态内存比 | Uniform | Uniform | 固定机型表 | 固定机型表 |
| SDK | scaleway-sdk-go | 自研 client | 自研 client | 自研 client | Azure SDK | 自研 client |
| Rollback | 30s 超时 | 30s 超时 | 30s 超时 | 2min 重试 | 20min 超时 | Defer 回滚 |
| Ambiguous Recovery | ✅ | ❌ | ✅ | ✅ | ✅ | ✅ |
| IAM 集成 | ✅ IAM API | ❌ | ❌ | ✅ API 签名 | ✅ Azure AD | ❌ |
| 安全组 | 支持 | ❌ | ✅ Firewall | ❌ | ✅ NSG | ❌ |
| 项目/组织隔离 | ✅ | ❌ | ❌ | ✅ Project | ✅ Resource Group | ❌ |

---

## 十、可二次开发点

| 方向 | 说明 |
|------|------|
| **Windows 支持** | 扩展 `Targets` 添加 Windows |
| **Coordinator 支持** | 实现 `CoordinatorSupported` 以支持 brokered 模式 |
| **Checkpoint 支持** | 实现 Scaleway Image/Snapshot checkpoint |
| **GPU 类** | 添加 Scaleway GPU 机型（如 GP1-XL、GPU-4090） |
| **安全组自动管理** | 实现 `scaleway.sshCIDRs` 的安全组自动更新 |
| **弹性 IP** | 支持保留和绑定弹性 IP |
| **卷存储** | 支持附加额外块存储 |
| **Placement Group** | 支持低延迟 placement group |
