---
title: Nebius provider实现细节深挖
summary: 对 Crabbox CLI 中 Nebius provider（前 Yandex Cloud）的完整实现分析，包含架构、CLI驱动、生命周期、无Tailscale支持等核心细节。
type: 报告
status: 有效
updated: 2026-08-30
---

# Nebius provider实现细节深挖

## 一、架构概览

```go
func (Provider) Spec() core.ProviderSpec {
    return core.ProviderSpec{
        Name:             "nebius",
        Family:           "nebius",
        Kind:             core.ProviderKindSSHLease,
        Targets:          []core.TargetSpec{{OS: core.TargetLinux}},
        Features:         core.FeatureSet{core.FeatureSSH, core.FeatureCrabboxSync, core.FeatureCleanup},
        Coordinator:      core.CoordinatorNever,
        ClassDisposition: core.ProviderClassDispositionUnmapped,
    }
}
```

**关键特性**：
- **仅 Linux**：无 Windows/macOS 支持
- **无 Tailscale**：明确不支持 `--tailscale`
- **Coordinator 不支持**：`CoordinatorNever`，仅 direct 模式
- **Class Unmapped**：无标准化 class profiles，直接使用 preset
- **CLI 驱动**：通过 Nebius CLI 进行所有操作
- **无 Default GPU**：需要显式指定 preset

---

## 二、配置选项

| Flag | 说明 |
|------|------|
| `--nebius-cli` | Nebius CLI 路径（必需） |
| `--nebius-parent-id` | 父项目/文件夹 ID（必需） |
| `--nebius-subnet-id` | VPC 子网 ID（必需） |
| `--nebius-region` | 区域 |
| `--nebius-platform` | 计算平台 |
| `--nebius-preset` | 实例 preset（必需） |
| `--nebius-image-family` | 镜像家族 |
| `--nebius-image` | 镜像 ID |
| `--nebius-user` | SSH 用户 |
| `--nebius-disk-size-gib` | 磁盘大小（GiB） |
| `--nebius-public-ip` | 公网 IP（`dynamic` 或 `none`） |
| `--nebius-recovery-policy` | 恢复策略（仅支持 `fail`） |
| `--nebius-ssh-keys` | SSH key 名称列表 |

### 2.1 环境变量

| 变量 | 说明 |
|------|------|
| `NEB_` 前缀 | Nebius CLI 认证配置 |

### 2.2 验证规则

```go
func (Provider) ValidateConfig(cfg core.Config) error {
    if strings.TrimSpace(neb.CLI) == "" {
        return exit(2, "nebius.cli is required")
    }
    if neb.DiskSizeGiB <= 0 {
        return exit(2, "nebius.diskSizeGiB must be positive")
    }
    if strings.ToLower(neb.PublicIP) != "" && strings.ToLower(neb.PublicIP) != "dynamic" && strings.ToLower(neb.PublicIP) != "none" {
        return exit(2, "nebius.publicIP must be dynamic or none")
    }
    return nil
}
```

---

## 三、Class Profiles

### 3.1 Unmapped 类定义

```go
func nebiusServerType(cfg Config) string {
    if strings.TrimSpace(cfg.ServerType) != "" {
        return strings.TrimSpace(cfg.ServerType)
    }
    return strings.TrimSpace(cfg.Nebius.Preset)
}
```

Nebius 使用 `ProviderClassDispositionUnmapped`，直接使用用户指定的 preset。

### 3.2 默认配置

| 参数 | 默认值 |
|------|--------|
| 默认用户 | `ubuntu` |
| 默认 SSH 端口 | `22` |
| 默认磁盘大小 | 需用户指定 |
| 公网 IP | `dynamic`（必需） |

---

## 四、租约生命周期

### 4.1 Acquire

```go
func (b *backend) acquireOnce(ctx context.Context, req AcquireRequest) (LeaseTarget, error) {
    // 1. 验证配置（CLI、ParentID、SubnetID、PublicIP、DiskSize）
    // 2. 验证不支持 Tailscale
    // 3. 创建 Nebius API client
    // 4. 列出所有实例
    // 5. 过滤 owned
    // 6. 分配 lease ID + slug
    // 7. 生成 SSH key
    // 8. 创建实例（cloud-init）
    // 9. 等待实例就绪
    // 10. 验证公网 IP
    // 11. SSH 就绪检查
    // 12. 更新 labels
    // 13. 持久化 claim
    // 回滚：30 秒超时删除实例
}
```

**Indeterminate Error 检测**：
```go
func isIndeterminateNebiusError(err error) bool {
    text := strings.ToLower(err.Error())
    return nebiusTimeoutToken.MatchString(text) ||
        strings.Contains(text, "timed out") ||
        strings.Contains(text, "connection reset") ||
        strings.Contains(text, "lost create response") ||
        strings.Contains(text, "context deadline exceeded") ||
        strings.Contains(text, "unexpected eof")
}
```

当创建返回网络超时、连接重置或 EOF 时，视为"不确定错误"：
- 持久化 recovery claim（`recovery=kept-after-failure` 或自动回滚）
- 保留 SSH 凭证供后续恢复

### 4.2 Resolve

```go
func (b *backend) Resolve(ctx context.Context, req ResolveRequest) (LeaseTarget, error) {
    // 1. 列出所有实例
    // 2. 按 CloudID 查找
    // 3. 按 alias 查找
    // 4. 验证 ownership
    // 5. 支持 claim-only recovery
}
```

### 4.3 Release

```go
func (b *backend) ReleaseLease(ctx context.Context, req ReleaseLeaseRequest) error {
    return b.deleteServer(ctx, b.Cfg, req.Lease.Server)
}
```

**删除流程**：
1. 验证 ownership
2. 检查 claim
3. 获取 live instance
4. 删除实例
5. 清理 claim

### 4.4 Cleanup

```go
func (b *backend) Cleanup(ctx context.Context, req CleanupRequest) error {
    // 1. 列出所有实例
    // 2. 过滤 owned
    // 3. 判断是否应该删除（TTL/idle timeout 过期）
    // 4. 清理 claim
    // 5. 删除实例
}
```

---

## 五、CLI 驱动架构

### 5.1 CLI Runner

Nebius provider 不直接调用 REST API，而是通过 Nebius CLI 进行所有操作：

```go
type cliRunner interface {
    run(ctx context.Context, args ...string) (cliResult, error)
}
```

### 5.2 Doctor 检查

```go
func (b *backend) Doctor(ctx context.Context, _ DoctorRequest) (DoctorResult, error) {
    client := newCLIRunner(b.Cfg.Nebius, b.RT)
    checks := []DoctorCheck{
        b.checkVersion(ctx, client),      // CLI 版本
        b.checkProfile(ctx, client),       // Profile 配置
        b.checkParentID(ctx, client),      // Parent ID
        b.checkSubnet(ctx, client),        // 子网
        b.checkPlatform(ctx, client),      // 平台
        b.checkImage(ctx, client),         // 镜像
        b.checkJSON(ctx, client),          // JSON 输出
    }
}
```

通过 CLI 进行以下检查：
- 版本验证
- Profile 可读性
- Parent ID 存在性
- 子网可访问性
- 平台可用性
- 镜像家族有效性
- JSON 输出兼容性

### 5.3 CLI 命令示例

```go
// 列出实例
client.run(ctx, "compute", "instance", "list", "--parent-id", parentID, "--format", "json")

// 创建实例
client.run(ctx, "compute", "instance", "create", ...)

// 删除实例
client.run(ctx, "compute", "instance", "delete", instanceID)
```

---

## 六、标签系统

### 6.1 Nebius 特有标签

```go
func nebiusLeaseLabels(cfg Config, leaseID, slug, state string, keep bool, now time.Time) map[string]string {
    labels := core.DirectLeaseLabels(cfg, leaseID, slug, providerName, "", keep, now)
    labels["state"] = state
    labels[nebiusScopeLabel] = core.ProviderClaimScope(providerName, cfg)
    return labels
}
```

### 6.2 Scope Label

```go
func addNebiusScopeLabels(labels map[string]string, cfg Config) map[string]string {
    labels[nebiusScopeLabel] = core.ProviderClaimScope(providerName, cfg)
    return labels
}
```

---

## 七、安全设计

### 7.1 CLI 认证

通过 Nebius CLI 的 profile 配置进行认证，支持 IAM 凭证。

### 7.2 错误脱敏

```go
func redactNebiusText(text string) string {
    // 脱敏 CLI 输出中的敏感信息
}
```

### 7.3 实例删除确认

```go
if confirmedAbsent {
    fmt.Fprintf(b.RT.Stderr, "nebius instance id=%s already absent; cleaning local lease state\n", server.DisplayID())
}
```

删除前验证实例是否存在，避免误删。

---

## 八、与 GCP/Linode/OVH/Scaleway/Lambda/Azure/Hetzner 对比

| 维度 | Nebius | GCP | Linode | OVH | Scaleway | Lambda | Azure | Hetzner |
|------|--------|-----|--------|-----|----------|--------|-------|---------|
| OS | Linux only | Linux only | Linux only | Linux only | Linux only | Linux only | Linux + Windows | Linux only |
| Tailscale | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| Coordinator | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ |
| Class Profiles | Unmapped | 动态内存比 | Uniform | Uniform | Uniform | Unmapped | 固定机型表 | 固定机型表 |
| 驱动方式 | CLI | REST API | REST API | REST API | SDK | REST API | SDK | REST API |
| 默认 GPU | ❌ | 可选 | ❌ | ❌ | 可选 | A10 | 可选 | ❌ |
| Rollback | 30s 超时 | 30s 超时 | 30s 超时 | 2min 重试 | 30s 超时 | 30s 超时 | 20min 超时 | Defer 回滚 |
| Ambiguous Recovery | ✅ | ❌ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ |
| 网络要求 | VPC/Subnet | VPC | ❌ | ❌ | 可选 | 防火墙规则集 | VNet | 可选 |
| Doctor 检查 | CLI 驱动 | API | API | API | API | API | API | API |

---

## 九、可二次开发点

| 方向 | 说明 |
|------|------|
| **Tailscale 支持** | 实现 `--tailscale` 支持 |
| **Coordinator 支持** | 实现 `CoordinatorSupported` 以支持 brokered 模式 |
| **Class Profiles** | 添加标准化 class 映射 |
| **Checkpoint 支持** | 实现 Nebius Image/Snapshot checkpoint |
| **GPU 支持** | 添加 GPU preset 支持 |
| **Windows 支持** | 扩展 `Targets` 添加 Windows |
| **直接 API 调用** | 替代 CLI 驱动，提高性能和可靠性 |
| **Spot 实例** | 支持抢占式实例 |
