---
title: Crabbox架构与Provider系统深读
summary: Crabbox独立仓库（Go CLI）的CLI命令路由、Provider接口分层、80+ provider适配器结构，以及AWS/Cloudflare/LocalContainer/CUA四个代表性provider的核心实现分析。
type: 方案
status: 有效
updated: 2026-08-29
---

# Crabbox架构与Provider系统深读

## 1. 仓库概况

| 维度 | 数据 |
|------|------|
| 语言 | Go（主仓1998个文件） |
| 定位 | 远程软件测试与执行控制平面 |
| 核心组件 | CLI（本地Go二进制）+ Coordinator（Cloudflare Workers / Node.js+PostgreSQL）+ Runner（远程SSH/沙箱） |
| 命令数 | ~50个顶级命令（run、warmup、prewarm、ssh、connect、checkpoint等） |

## 2. CLI命令架构

`internal/cli/app.go` 采用**命令路由表**模式：

```go
switch args[0] {
case "run":       return a.runCommand(ctx, args)
case "warmup":    return a.warmup(ctx, args)
case "prewarm":   return a.prewarm(ctx, args)
case "ssh":       return a.ssh(ctx, args)
case "connect":   return a.connect(ctx, args)
// ... ~50个命令
}
```

`printHelp()` 方法集中维护了完整的帮助文本（含命令示例、环境变量、配置项），是用户可见的CLI合同。

## 3. Provider接口分层体系

`internal/cli/provider_backend.go` 定义了**20+接口**，形成严格的能力分层：

### 3.1 核心接口

| 接口 | 必选方法 | 作用 |
|------|----------|------|
| `Provider` | Name, Aliases, Spec, RegisterFlags, ApplyFlags, Configure |  provider注册与配置入口 |
| `Backend` | Spec | 运行时后端标识 |
| `SSHLeaseBackend` | Resolve, Acquire, List, ReleaseLease | SSH租约全生命周期 |
| `DelegatedRunBackend` | Warmup, Run, List, Status, Stop | 委托运行（无SSH） |

### 3.2 可选能力接口（按需实现）

- **诊断**：`DoctorProvider` / `DoctorBackend`
- **架构能力**：`ProviderArchitectureCapability`、`ProviderConfigArchitectureDescriber`
- **路由**：`ProviderCommandRouter`、`ProviderRoutingFlagProvider`
- **快照**：`NativeCheckpointLifecycleProvider`、`NativeCheckpointForkProvider`
- **暂停恢复**：`PausableBackend`
- **桌面凭证**：`DesktopCredentialProvider`
- **资源清理**：`CleanupBackend`、`ConfirmedAbsentLocalStateCleaner`

### 3.3 Provider三种Kind

```go
const (
    ProviderKindSSHLease       ProviderKind = "ssh-lease"        // 主流：EC2、Azure、Hetzner
    ProviderKindDelegatedRun   ProviderKind = "delegated-run"    // 无SSH：Cloudflare Workers、Lambda
    ProviderKindServiceControl ProviderKind = "service-control"  // 服务控制：CUA
)
```

## 4. Provider适配器实现模式

80+ provider统一遵循**固定骨架**：

```
internal/providers/<provider>/
├── provider.go      # 注册、Spec、类映射、实例类型选择
├── backend.go       # 核心后端（SSHLeaseBackend / DelegatedRunBackend）
├── core.go          # 平台特定类型与辅助逻辑
├── flags.go         # CLI参数注册与解析
├── client.go        # API/SDK客户端（如AWS SDK、Azure SDK）
├── sync.go          # 可选：同步逻辑（rsync/archive）
└── *_test.go        # 单元测试
```

## 5. 代表性Provider分析

### 5.1 AWS（ssh-lease + brokered）

**文件**：`internal/providers/aws/`

| 特性 | 实现 |
|------|------|
| OS支持 | Linux、Windows（normal/wsl2）、macOS |
| 类映射 | 6级（tiny/small/standard/fast/large/beast）× 3架构（AMD64/ARM64/Mac） |
| 实例选择 | C7/M7/R7（x86）与C7G/M7G/R7G（ARM64）内存GiB/vCPU公式推导 |
| Native Checkpoint | AMI（Linux/Mac/Windows）与EBS快照双路径 |
| Coordinator | Supported（支持broker托管凭证） |

**关键设计**：`PrepareLeaseClaimEndpoint` 执行**所有权校验**，拒绝将AWS租约重写为其他provider或 mismatched 标签/CloudID，防止租约劫持。

### 5.2 Cloudflare（delegated-run + coordinator-never）

**文件**：`internal/providers/cloudflare/`

| 特性 | 实现 |
|------|------|
| Kind | DelegatedRun（无SSH） |
| 目标 | Linux AMD64 only |
| 特性集 | ArchiveSync + Cleanup + RunSession |
| Coordinator | Never（本地直接调用Cloudflare API） |
| 运行环境 | Cloudflare Workers + Durable Object |

**特点**：作为delegated-run的典型，CLI不直接SSH到runner，而是通过Cloudflare API提交任务，结果通过Worker stream回传。适合边缘部署、最小化运维。

### 5.3 LocalContainer（ssh-lease + local）

**文件**：`internal/providers/localcontainer/`

| 特性 | 实现 |
|------|------|
| Kind | SSHLease（本地模拟） |
| 目标 | Linux only |
| 特性集 | SSH + CrabboxSync + Cleanup + Desktop + Browser + CacheVolume + Checkpoint + Fork |
| 运行时 | Docker Desktop / OrbStack / Colima / Podman |
| Checkpoint | Docker commit（不支持docker-socket模式） |

**特点**：本地开发首选，通过Docker/Podman提供隔离环境。Checkpoint利用`docker commit`创建镜像，fork时恢复为容器。

### 5.4 CUA（service-control）

**文件**：`internal/providers/cua/`

| 特性 | 实现 |
|------|------|
| Kind | ServiceControl |
| 目标 | Linux、macOS、Windows |
| 特性集 | 空（无租约、无SSH） |
| Coordinator | Never |
| 关联 | bridge.go集成OpenClaw主仓的Computer Use v2契约 |

**特点**：作为ServiceControl provider，不参与租约或运行，而是作为**服务控制面**，通过bridge与OpenClaw主仓的CUA驱动通信，实现GUI自动化任务的桥接。

## 6. 与OpenClaw主仓的集成点

Crabbox作为OpenClaw的**扩展执行层**，通过以下方式集成：

1. **Provider协议**：OpenClaw的`crabbox`扩展（27文件）通过CLI桥接，调用`run`/`warmup`/`prewarm`等命令
2. **CUA Bridge**：`internal/providers/cua/bridge.go` 实现Computer Use v2契约，与主仓`cua-computer`扩展双向通信
3. **Fleet集成**：主仓`fleet/cell-profile`定义的container配置（image/runtime/network）对应Crabbox的`LeaseOptions`
4. **Artifacts**：`FeatureRunArtifacts` / `FeatureRunDownloads` 支持运行产物回传，与OpenClaw的审批流结合

## 7. 可二次开发方向

| 方向 | 位置 | 复杂度 | 说明 |
|------|------|--------|------|
| 新增Provider | `internal/providers/<new>/` | 高 | 实现Provider + Backend接口，需对接目标平台API |
| 扩展CLI命令 | `internal/cli/<command>.go` | 中 | 在app.go路由表中添加新命令 |
| 自定义Flags | `internal/cli/flags_*.go` | 中 | 扩展LeaseOptions与Config模型 |
| Bridge集成 | `internal/providers/cua/bridge.go` | 高 | 实现与外部Agent框架的双向通信协议 |
| Artifacts处理 | `internal/cli/artifacts_*.go` | 中 | 定制运行产物收集、转换、发布逻辑 |

## 8. 核心结论

1. **接口设计极为精细**：20+能力接口允许provider按需声明能力（如NativeCheckpoint、PauseResume、MCP），避免"胖接口"强制实现
2. **三种Kind覆盖全场景**：SSHLease（云VM）、DelegatedRun（边缘/无SSH）、ServiceControl（服务控制）形成完整谱系
3. **Provider骨架高度统一**：80+ provider的代码结构一致，新增provider有明确模板
4. **安全边界清晰**：`PrepareLeaseClaimEndpoint` 做租约身份绑定，`childCredentialBoundaryCommandRunner` 限制子进程环境变量，`stripControllerAcquireIdentityEnv` 隔离控制器凭证
5. **与OpenClaw深度耦合**：CUA bridge、Fleet cell profile、Artifacts流转是三大集成枢纽
