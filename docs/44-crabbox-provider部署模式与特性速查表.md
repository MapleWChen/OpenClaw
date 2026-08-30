---
title: Crabbox Provider部署模式与特性速查表
summary: 80+ provider按部署模式（Brokered/Direct/Delegated/External）和目标OS分类的速查表，以及各provider的特性集（SSH/Sync/Desktop/Browser/Checkpoint/Fork/PauseResume/MCP等）。
type: 方案
status: 有效
updated: 2026-08-29
---

# Crabbox Provider部署模式与特性速查表

## 1. 按部署模式分类

### 1.1 Brokered（Coordinator托管凭证）

| Provider | 别名 | 目标OS | 特性集 | 说明 |
|----------|------|--------|--------|------|
| aws | - | Linux/Windows/macOS | SSH+Sync+Desktop+Browser+Code+Checkpoint+Fork+RunSession | EC2/ECS，支持AMI/EBS快照 |
| azure | - | Linux/Windows | SSH+Sync+Desktop+Browser+Code+Tailscale+Checkpoint | Azure VMs，支持Tailscale |
| gcp | google, google-cloud | Linux | SSH+Sync+Tailscale | GCE VMs |
| hetzner | - | Linux | SSH+Sync+Desktop+Browser+Code+Tailscale | 欧洲主流云 |
| daytona | daytona | Linux | SSH+Checkpoint+Fork | 托管dev sandbox |

### 1.2 Direct（本地凭证直连）

| Provider | 别名 | 目标OS | 特性集 | 说明 |
|----------|------|--------|--------|------|
| digitalocean | - | Linux | SSH+Cleanup | Droplets |
| linode | - | Linux | SSH+Cleanup | Linode instances |
| hostinger | - | Linux | SSH | VPS，需显式购买opt-in |
| proxmox | - | Linux | SSH+Cleanup+Checkpoint+Fork | 私有KVM集群 |
| xcp-ng | - | Linux | SSH+Cleanup+Checkpoint+Fork | 自托管XCP-ng池 |
| incus | - | Linux | SSH+Checkpoint | Incus容器 |
| firecracker | - | Linux | SSH+Cleanup+Checkpoint | 微VM，需KVM host |
| parallels | - | Linux/macOS/Windows | SSH+Desktop+Checkpoint+Fork | Parallels Desktop |
| ssh | static, static-ssh | Linux/macOS/Windows | SSH | 现有机器，不 provisioning |
| local-container | docker, container, local-docker | Linux | SSH+Sync+Desktop+Browser+CacheVolume+Checkpoint+Fork | Docker Desktop/OrbStack/Colima/Podman |
| apple-container | apple, applecontainer | Linux | SSH+Cleanup | Apple Silicon容器 |
| apple-machine | applemachine | Linux | SSH+Cleanup+Checkpoint+Fork | Apple Container Machine |
| apple-vm | applevm | Linux ARM64 | SSH+Cleanup+Checkpoint+Fork | Apple Virtualization.framework |
| exe-dev | exe, exedev | Linux | SSH | exe.dev公共SSH |
| kubevirt | kubernetes-vm | Linux | SSH | KubeVirt VMs |
| external | exec-provider | Linux | 自定义 | 自定义可执行程序 |
| namespace-devbox | namespace, namespace-devboxes | Linux | SSH | Namespace.so Devboxes |
| namespace-instance | namespace-compute | Linux | SSH | Namespace Compute |
| semaphore | sem | Linux | SSH | Semaphore CI job |
| sprites | sprites | Linux | SSH | Sprites microVMs |
| tenki | tenki | Linux | SSH | Tenki sandbox |
| coder | coder | Linux | SSH | Coder workspaces |
| morph | morph | Linux | SSH+Checkpoint+Fork | Morph Cloud |
| runpod | run-pod, runpodio | Linux | SSH | GPU pods |
| ascii-box | ascii, asciibox | Linux | SSH | ASCII Box sandbox |
| scaleway | - | Linux | SSH | Scaleway VMs |
| ovh | - | Linux | SSH | OVH VMs |
| vultr | - | Linux | SSH | Vultr VMs |
| vast | - | Linux | SSH | Vast.ai GPU |
| nebius | - | Linux | SSH | Nebius (前Yandex Cloud) |
| railway | - | Linux | SSH | Railway.app |
| tensorlake | - | Linux | SSH | TensorLake GPU |
| mxc | - | Linux | SSH | MXC Cloud |
| sealosdevbox | - | Linux | SSH | Sealos Devbox |
| opencomputer | - | Linux | SSH | OpenComputer |
| smolvm | - | Linux | SSH | SmolVM |
| hyperv | - | Windows | SSH | Hyper-V |
| windowssandbox | - | Windows | SSH | Windows Sandbox |

### 1.3 Delegated（委托执行，无SSH）

| Provider | 目标 | 运行环境 | 特性集 | 说明 |
|----------|------|----------|--------|------|
| cloudflare | Linux | Workers + Durable Object | ArchiveSync+Cleanup+RunSession | 边缘部署 |
| cloudflare-sandbox | Linux | Workers Sandbox | ArchiveSync+Cleanup+RunSession+MCP | 带MCP支持 |
| cloudflare-dynamic-workers | Linux | Workers | ArchiveSync+Cleanup+RunSession | 动态Worker |
| cloud-run-sandbox | Linux | Google Cloud Run | ArchiveSync+Cleanup+RunSession | GCR sandbox |
| aws-lambda-microvm | Linux ARM64 | Lambda Firecracker | ArchiveSync+Cleanup+PauseResume+RunSession | 无服务器 |
| code-sandbox | Linux | CodeSandbox API | ArchiveSync+Cleanup+RunSession | CodeSandbox集成 |
| agentsandbox | Linux | AgentSandbox | ArchiveSync+Cleanup+RunSession | Agent专用沙箱 |
| anthropic-sandbox-runtime | Linux | Anthropic Sandbox | ArchiveSync+Cleanup+RunSession | Anthropic运行时 |
| cubesandbox | Linux | CubeSandbox | ArchiveSync+Cleanup+RunSession | Cube平台 |
| dockersandbox | Linux | Docker | ArchiveSync+Cleanup+RunSession | Docker沙箱 |
| fastapicloud | Linux | FastAPI Cloud | ArchiveSync+Cleanup+RunSession | FastAPI后端 |
| vercel-sandbox | Linux | Vercel | ArchiveSync+Cleanup+RunSession | Vercel沙箱 |
| upstashbox | Linux | Upstash | ArchiveSync+Cleanup+RunSession | Upstash集成 |
| wandb | Linux | Weights & Biases | ArchiveSync+Cleanup+RunSession | ML实验跟踪 |
| crownest | Linux | Crownest | ArchiveSync+Cleanup+RunSession | Crownest平台 |

### 1.4 External（外部可执行）

| Provider | 目标 | 说明 |
|----------|------|------|
| external | Linux | 用户自定义可执行程序实现Crabbox provider协议 |

## 2. 按特性集分类

### 2.1 FeatureSSH（支持SSH连接）

AWS、Azure、GCP、Hetzner、DigitalOcean、Linode、Hostinger、Proxmox、XCP-ng、Incus、Firecracker、Parallels、SSH、LocalContainer、AppleContainer、AppleMachine、AppleVM、ExeDev、KubeVirt、External、NamespaceDevbox、NamespaceInstance、Semaphore、Sprites、Tenki、Coder、Daytona、Morph、RunPod、AsciiBox、Scaleway、OVH、Vultr、Vast、Nebius、Railway、TensorLake、MXC、SealosDevbox、OpenComputer、SmolVM、HyperV、WindowsSandbox

### 2.2 FeatureDesktop（支持桌面环境/VNC）

AWS、Azure、Hetzner、LocalContainer、Parallels

### 2.3 FeatureBrowser（支持浏览器自动化）

AWS、Azure、LocalContainer

### 2.4 FeatureCode（支持Web Code Editor）

AWS、Azure

### 2.5 FeatureTailscale（支持Tailscale VPN）

AWS、Azure、GCP、Hetzner

### 2.6 FeatureCheckpoint（支持工作区快照）

AWS、Azure、LocalContainer、Proxmox、XCP-ng、Incus、Firecracker、Parallels、AppleMachine、AppleVM、Daytona、Morph

### 2.7 FeatureFork（支持从快照fork新实例）

LocalContainer、Proxmox、XCP-ng、Daytona、Morph、Parallels

### 2.8 FeaturePauseResume（支持暂停/恢复）

Cloudflare、AWSLambdaMicroVM

### 2.9 FeatureMCP（支持MCP Attachments）

CloudflareSandbox、CUA

### 2.10 FeatureCacheVolume（支持缓存卷）

LocalContainer

## 3. 按目标OS分类

### 3.1 Linux（绝大多数）

所有Provider均支持Linux，包括所有SSHLease和DelegatedRun类。

### 3.2 Windows

| Provider | 别名 | 模式 | 特性 |
|----------|------|------|------|
| aws | - | normal/wsl2 | SSH+Sync+Desktop+Browser+Code+Checkpoint |
| azure | - | normal/wsl2 | SSH+Sync+Desktop+Browser+Code+Tailscale+Checkpoint |
| hyperv | - | normal | SSH |
| windowssandbox | - | normal | SSH |
| parallels | - | normal | SSH+Desktop+Checkpoint+Fork |
| ssh | static, static-ssh | normal/wsl2 | SSH |

### 3.3 macOS

| Provider | 别名 | 说明 |
|----------|------|------|
| aws | - | mac2.metal/mac2-m2.metal/mac2-m2pro.metal/mac-m4.metal等 |
| parallels | - | Parallels Desktop本地或远程 |
| apple-container | apple, applecontainer | Apple Silicon容器 |
| apple-machine | applemachine | Apple Container Machine |
| apple-vm | applevm | Apple Virtualization.framework |
| ssh | static, static-ssh | 现有macOS机器 |

### 3.4 Cross-platform

| Provider | 支持OS | 说明 |
|----------|--------|------|
| ssh | Linux/macOS/Windows | 通用SSH |
| parallels | Linux/macOS/Windows | Parallels Desktop |
| local-container | Linux | 实际仅Linux容器 |

## 4. 快速参考

### 4.1 按场景推荐

| 场景 | 推荐Provider | 理由 |
|------|-------------|------|
| 本地开发测试 | local-container | 零配置，Docker/Podman隔离 |
| 云CI/CD | aws/azure/gcp/hetzner | 类映射完善，支持checkpoint |
| 边缘执行 | cloudflare | Workers部署，最小运维 |
| 无服务器 | aws-lambda-microvm | Lambda Firecracker，pause/resume |
| macOS专属 | aws（mac2.metal）| 云端macOS |
| Apple Silicon本地 | apple-vm | 原生Virtualization.framework |
| 私有云 | proxmox/xcp-ng | 自托管KVM |
| GPU训练 | runpod/vast/tensorlake | GPU pods |
| 代码审查 | code-sandbox | 浏览器内IDE |
| 实验跟踪 | wandb | ML实验+执行 |

### 4.2 特性覆盖矩阵

| Provider | SSH | Desktop | Browser | Code | Tailscale | Checkpoint | Fork | PauseResume | MCP |
|----------|-----|---------|---------|------|-----------|------------|------|-------------|-----|
| aws | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ |
| azure | ✅ | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ |
| gcp | ✅ | ❌ | ❌ | ❌ | ✅ | ❌ | ❌ | ❌ | ❌ |
| hetzner | ✅ | ✅ | ✅ | ✅ | ✅ | ❌ | ❌ | ❌ | ❌ |
| local-container | ✅ | ✅ | ✅ | ❌ | ❌ | ✅ | ✅ | ❌ | ❌ |
| cloudflare | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ |
| aws-lambda-microvm | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ | ❌ |
| cloudflare-sandbox | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ✅ |
| cua | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |
| parallels | ✅ | ✅ | ❌ | ❌ | ❌ | ✅ | ✅ | ❌ | ❌ |
| proxmox | ✅ | ❌ | ❌ | ❌ | ❌ | ✅ | ✅ | ❌ | ❌ |
| runpod | ✅ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ | ❌ |

## 5. 新增Provider检查清单

- [ ] 创建 `internal/providers/<name>/` 目录
- [ ] 实现 `provider.go`：注册、Spec、类映射、实例类型
- [ ] 实现 `backend.go`：核心后端（SSHLeaseBackend/DelegatedRunBackend）
- [ ] 实现 `core.go`：平台特定类型与辅助逻辑
- [ ] 实现 `flags.go`：CLI参数注册与解析
- [ ] 实现 `client.go`：API/SDK客户端
- [ ] 可选：`sync.go`（同步）、`claims.go`（claim）、`doctor.go`（健康检查）
- [ ] 编写 `*_test.go` 单元测试
- [ ] 在 `internal/cli/provider_backend.go` 注册provider
