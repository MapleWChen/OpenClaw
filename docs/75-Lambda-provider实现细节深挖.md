---
title: Lambda provider实现细节深挖
summary: 对 Crabbox CLI 中 Lambda provider（Lambda.ai GPU 云）的完整实现分析，包含架构、生命周期、DelegatedRun、ambiguous create recovery 等核心细节。
type: 报告
status: 有效
updated: 2026-08-30
---

# Lambda provider实现细节深挖

## 一、架构概览

```go
func (Provider) Spec() core.ProviderSpec {
    return core.ProviderSpec{
        Name:             "lambda",
        Family:           "lambda",
        Kind:             core.ProviderKindSSHLease,
        Targets:          []core.TargetSpec{{OS: core.TargetLinux}},
        Features:         core.FeatureSet{core.FeatureSSH, core.FeatureCrabboxSync, core.FeatureCleanup, core.FeatureTailscale},
        Coordinator:      core.CoordinatorNever,
        ClassDisposition: core.ProviderClassDispositionUnmapped,
    }
}
```

**关键特性**：
- **仅 Linux**：无 Windows/macOS 支持
- **Tailscale 支持**：direct provider 支持完整 Tailscale
- **Coordinator 不支持**：`CoordinatorNever`，仅 direct 模式
- **Class Unmapped**：无标准化 class profiles，直接使用 GPU 机型
- **DelegatedRun**：支持委托执行模式
- **默认 GPU**：`gpu_1x_a10`（1×A10 24GB）
- **Ambiguous Create Recovery**：具备实例和 SSH key 的创建不确定性恢复机制

---

## 二、配置选项

| Flag | 说明 |
|------|------|
| `--lambda-region` | 区域（默认 `us-west-1`） |
| `--lambda-type` | 机型（默认 `gpu_1x_a10`） |
| `--lambda-image` | 镜像 ID（与 imageFamily 互斥） |
| `--lambda-image-family` | 镜像家族（默认 `lambda-stack-24-04`） |
| `--lambda-firewall-ruleset` | 防火墙规则集名称 |
| `--lambda-filesystem-names` | 文件系统名称列表 |
| `LAMBDA_API_KEY` | API Key（必需） |

### 2.1 镜像配置

```go
func imageForConfig(cfg core.Config) string {
    return strings.TrimSpace(cfg.Lambda.Image)
}

func imageFamilyForConfig(cfg core.Config) string {
    if strings.TrimSpace(cfg.Lambda.Image) != "" {
        return ""
    }
    return firstNonBlank(cfg.Lambda.ImageFamily, defaultImageFamily)
}
```

支持两种镜像指定方式：
- `lambda.image`：直接指定镜像 ID
- `lambda.imageFamily`：指定镜像家族（如 `lambda-stack-24-04`）

两者互斥。

---

## 三、Class Profiles

### 3.1 Unmapped 类定义

```go
func serverTypeForClass(class string) string {
    switch strings.ToLower(strings.TrimSpace(class)) {
    case "tiny", "small", "standard", "fast", "large", "beast":
        return defaultType
    default:
        return defaultType
    }
}
```

Lambda 使用 `ProviderClassDispositionUnmapped`，所有标准 class 均映射到默认机型 `gpu_1x_a10`。

### 3.2 默认机型

| 参数 | 值 |
|------|-----|
| 默认类型 | `gpu_1x_a10` |
| 默认镜像家族 | `lambda-stack-24-04` |
| 默认区域 | `us-west-1` |
| 默认用户 | `ubuntu` |
| 默认 SSH 端口 | `22` |

---

## 四、租约生命周期

### 4.1 Acquire

```go
func (b *backend) acquireOnce(ctx context.Context, req core.AcquireRequest) (core.LeaseTarget, error) {
    // 1. 验证配置（Region、Type、Image/ImageFamily）
    // 2. 验证仅 Linux、Tailscale auth key
    // 3. 创建 Lambda API client
    // 4. 列出所有实例
    // 5. 过滤 owned
    // 6. 分配 lease ID + slug
    // 7. 生成 SSH key
    // 8. 确保 SSH key（已存在则复用）
    // 9. 启动实例
    // 10. 等待实例就绪（active + 公网 IP，5 分钟超时）
    // 11. SSH 就绪检查
    // 12. 持久化 claim
    // 回滚：30 秒超时终止实例 + 删除 SSH key
}
```

**Ambiguous Create Recovery**：
```go
func isAmbiguousLambdaMutationError(err error) bool {
    var apiErr *APIError
    if !errors.As(err, &apiErr) {
        return true
    }
    return apiErr.Status >= 500 || apiErr.Status == 408 || apiErr.Status == 429
}
```

当创建返回 5xx、408（超时）或 429（限流）时，视为"模糊创建"：
- 持久化 recovery claim（`recovery=ambiguous-create`）
- 保留 SSH 凭证供后续恢复
- 不立即回滚，等待后续 reconcile

**回滚机制**：
```go
func rollbackLambdaAcquire(client lambdaAPI, instanceID string, key lambdaSSHKeyIdentity) error {
    ctx, cancel := context.WithTimeout(context.Background(), 30*time.Second)
    defer cancel()
    if instanceID != "" {
        client.TerminateInstances(ctx, []string{instanceID})
    }
    if key.Created && key.ID != "" {
        client.DeleteSSHKey(ctx, key.ID)
    }
}
```

### 4.2 Resolve

```go
func (b *backend) Resolve(ctx context.Context, req core.ResolveRequest) (core.LeaseTarget, error) {
    // 1. 列出所有实例
    // 2. 按 CloudID 查找 claim
    // 3. 按 alias 查找
    // 4. 验证 claim identity
    // 5. 支持 claim-only recovery（ambiguous-create）
}
```

**Ambiguous Launch Recovery**：
```go
func ambiguousLaunchClaimForInstance(item Instance, instances []Instance) (core.LeaseClaim, bool, error) {
    // 按 SSH key name 匹配 recovery claim
    for _, claim := range claims {
        if claim.Provider != providerName || claim.CloudID != "" || claim.Labels[lambdaRecoveryKeyLabel] != "ambiguous-create" {
            continue
        }
        keyName := strings.TrimSpace(claim.Labels[lambdaKeyNameLabel])
        if _, ok := keyNames[keyName]; ok {
            matched = claim
            found = true
        }
    }
    // 验证唯一性
    return validateUniqueAmbiguousLaunchInstance(item.ID, instances, matched)
}
```

### 4.3 Release

```go
func (b *backend) ReleaseLease(ctx context.Context, req core.ReleaseLeaseRequest) error {
    return b.deleteServer(ctx, b.cfg, req.Lease.Server)
}
```

**删除流程**：
1. 验证 claim snapshot
2. 获取 live instance（如存在）
3. 终止实例
4. 删除 SSH key（如果 owned）
5. 清理 claim

### 4.4 Cleanup

```go
func (b *backend) Cleanup(ctx context.Context, req core.CleanupRequest) error {
    // 使用 shared.CleanupServers 通用清理逻辑
}
```

---

## 五、SSH Key 管理

### 5.1 确保 SSH Key

```go
func (b *backend) ensureSSHKey(ctx context.Context, client lambdaAPI, name, publicKey string) (lambdaSSHKeyIdentity, error) {
    keys, err := client.ListSSHKeys(ctx)
    // 查找已存在的 key
    for _, key := range keys {
        if key.Name == name {
            if strings.TrimSpace(key.PublicKey) != strings.TrimSpace(publicKey) {
                return lambdaSSHKeyIdentity{}, core.Exit(2, "lambda SSH key %q already exists with different public key", name)
            }
            return lambdaSSHKeyIdentity{ID: key.ID, Name: key.Name, Created: false}, nil
        }
    }
    // 创建新 key
    key, err := client.AddSSHKey(ctx, AddSSHKeyRequest{Name: name, PublicKey: publicKey})
    return lambdaSSHKeyIdentity{ID: key.ID, Name: key.Name, Created: true}, nil
}
```

支持 key 复用，避免重复创建。

### 5.2 Key 名称限制

```go
func providerKeyForLease(leaseID string) string {
    key := core.ProviderKeyForLease(leaseID)
    if len(key) > 64 {
        key = key[:64]
    }
    return strings.TrimRight(key, "-")
}
```

Lambda API 限制 key name 最大 64 字符。

---

## 六、实例名称生成

### 6.1 名称规范化

```go
func lambdaInstanceName(leaseID, slug string) string {
    name := strings.ToLower(core.LeaseProviderName(leaseID, slug))
    // 只保留小写字母、数字和连字符
    for _, r := range name {
        if (r >= 'a' && r <= 'z') || (r >= '0' && r <= '9') || r == '-' {
            b.WriteRune(r)
        }
    }
    // 限制 63 字符（DNS 标签限制）
    if len(out) > 63 {
        out = strings.Trim(out[:63], "-")
    }
    return out
}
```

Lambda 实例名称需符合 DNS 标签规范：小写字母、数字、连字符，最大 63 字符。

---

## 七、标签系统

### 7.1 Lambda 特有标签

```go
const (
    lambdaKeyIDLabel      = "lambda_key_id"
    lambdaKeyNameLabel    = "lambda_key_name"
    lambdaKeyOwnedLabel   = "lambda_key_owned"
    lambdaRecoveryKeyLabel = "lambda_recovery"
)
```

### 7.2 标签应用

```go
func lambdaLabelsWithKey(labels map[string]string, key lambdaSSHKeyIdentity) map[string]string {
    labels[lambdaKeyIDLabel] = key.ID
    labels[lambdaKeyNameLabel] = key.Name
    labels[lambdaKeyOwnedLabel] = fmt.Sprint(key.Created)
    return labels
}
```

---

## 八、安全设计

### 8.1 API 认证

使用 `LAMBDA_API_KEY` 环境变量进行 Bearer Token 认证。

### 8.2 终端状态检测

```go
func isTerminalInstanceStatus(status string) bool {
    switch strings.ToLower(strings.TrimSpace(status)) {
    case "terminated", "terminating", "preempted", "unhealthy":
        return true
    default:
        return false
    }
}
```

防止无限等待已终止或预empted的实例。

### 8.3 Claim Snapshot 验证

```go
func revalidateLambdaClaimSnapshot(server core.Server) (core.LeaseClaim, error) {
    // 1. 验证 labels
    // 2. 检查 claim snapshot
    // 3. 验证 provider/lease/slug 匹配
    // 4. 验证 CloudID 一致
    // 5. 重新读取 claim
    // 6. 验证 ownership matches
    // 7. 验证 labels 未变化
}
```

Lambda provider 使用严格的 claim snapshot 验证，确保所有操作都在 exact local claim 基础上进行。

---

## 九、启动配置

### 9.1 Launch Request

```go
func (b *backend) launchRequest(cfg core.Config, leaseID, slug, publicKey string, key lambdaSSHKeyIdentity, keep bool, now time.Time) LaunchInstanceRequest {
    req := LaunchInstanceRequest{
        RegionName:       regionForConfig(cfg),
        InstanceTypeName: typeForConfig(cfg),
        Quantity:         1,
        SSHKeyNames:      []string{key.Name},
        UserData:         lambdaUserData(cfg, publicKey),
    }
    if image := imageForConfig(cfg); image != "" {
        req.ImageID = image
    } else {
        req.ImageFamily = imageFamilyForConfig(cfg)
    }
    // 防火墙规则集
    if ruleset := strings.TrimSpace(cfg.Lambda.FirewallRuleset); ruleset != "" {
        req.FirewallRulesetName = ruleset
    }
    // 文件系统挂载
    for _, mount := range cfg.Lambda.FilesystemMounts {
        req.FileSystemMounts = append(req.FileSystemMounts, FilesystemMountRequest{
            Name:      strings.TrimSpace(mount.Name),
            MountPath: strings.TrimSpace(mount.MountPath),
        })
    }
    return req
}
```

支持：
- 自定义镜像或镜像家族
- 防火墙规则集
- 多文件系统挂载

---

## 十、与 GCP/Linode/OVH/Scaleway/Azure/Hetzner 对比

| 维度 | Lambda | GCP | Linode | OVH | Scaleway | Azure | Hetzner |
|------|--------|-----|--------|-----|----------|-------|---------|
| OS | Linux only | Linux only | Linux only | Linux only | Linux only | Linux + Windows | Linux only |
| Tailscale | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Coordinator | ❌ | ✅ | ❌ | ❌ | ❌ | ✅ | ✅ |
| Class Profiles | Unmapped | 动态内存比 | Uniform | Uniform | Uniform | 固定机型表 | 固定机型表 |
| 默认 GPU | A10 | 无 | 无 | 无 | 可选 | 可选 | 无 |
| DelegatedRun | ✅ | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ |
| Rollback | 30s 超时 | 30s 超时 | 30s 超时 | 2min 重试 | 30s 超时 | 20min 超时 | Defer 回滚 |
| Ambiguous Recovery | ✅ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ |
| 防火墙 | 规则集 | ❌ | Firewall | ❌ | 安全组 | NSG | ❌ |
| 文件系统 | 支持 | ❌ | ❌ | ❌ | 卷存储 | 磁盘 | LVM |

---

## 十一、可二次开发点

| 方向 | 说明 |
|------|------|
| **Windows 支持** | 扩展 `Targets` 添加 Windows |
| **Coordinator 支持** | 实现 `CoordinatorSupported` 以支持 brokered 模式 |
| **Class Profiles** | 添加标准化 GPU 类映射（tiny/small/standard/fast/large/beast） |
| **Checkpoint 支持** | 实现 Lambda Image/Snapshot checkpoint |
| **Spot 实例** | 支持 Lambda Spot 实例（低价抢占式） |
| **多文件系统** | 扩展文件系统挂载配置 |
| **网络配置** | 支持 VPC/子网配置 |
| **GPU 监控** | 集成 Lambda GPU 监控指标 |
