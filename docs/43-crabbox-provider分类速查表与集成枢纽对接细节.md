---
title: Crabbox Provider分类速查表与集成枢纽对接细节
summary: 80+ provider按Kind、部署模式、特性集分类速查，以及CUA bridge、Fleet cell profile、Artifacts流转三大集成枢纽与OpenClaw主仓的对接细节。
type: 方案
status: 有效
updated: 2026-08-29
---

# Crabbox Provider分类速查表与集成枢纽对接细节

## 1. Provider分类速查表

### 1.1 按Kind分类

| Kind | 数量 | 代表Provider | 特点 |
|------|------|-------------|------|
| SSHLease | ~50 | AWS、Azure、Hetzner、DigitalOcean、Proxmox、Parallels、LocalContainer | 主流，提供SSH租约，支持完整的生命周期管理（Acquire/List/Release） |
| DelegatedRun | ~15 | Cloudflare、CloudflareSandbox、CloudRunSandbox、AWSLambdaMicroVM、CodeSandbox | 无SSH，通过API提交任务，结果流式回传 |
| ServiceControl | ~3 | CUA、Boxd、Superserve | 不参与租约，作为服务控制面与其他系统集成 |

### 1.2 按部署模式分类

| 部署模式 | Provider | 说明 |
|----------|----------|------|
| Brokered（需Coordinator托管凭证） | AWS、Azure、GCP、Hetzner、Daytona | 凭证由Coordinator管理，支持spend caps、共享历史、自动清理 |
| Direct（本地凭证直连） | DigitalOcean、Linode、Hostinger、Proxmox、XCP-ng、Incus、Firecracker、LocalContainer | 凭证存储在本地CLI配置，适合个人/私有基础设施 |
| Delegated（委托执行） | Cloudflare、CloudflareSandbox、CloudRunSandbox、AWSLambdaMicroVM | CLI不直接SSH，通过API委托给远程执行环境 |
| External（外部可执行） | External | 用户自定义的可执行程序实现Crabbox provider协议 |

### 1.3 按目标OS分类

| 目标OS | Provider | 备注 |
|--------|----------|------|
| Linux | 绝大多数 | 主流目标，支持所有类（tiny/beast） |
| Windows | AWS、Azure、HyperV、Windowssandbox | 需指定WindowsMode（normal/wsl2） |
| macOS | AWS（mac2.metal）、Azure（不支持）、Parallels、AppleContainer、AppleVM、Tart | Apple Silicon原生支持 |
| Cross-platform | SSH、Parallels、LocalContainer | 跨OS支持 |

### 1.4 按特性集分类

| 特性 | 实现Provider | 说明 |
|------|-------------|------|
| FeatureSSH | AWS、Azure、GCP、Hetzner、LocalContainer等 | 支持SSH连接 |
| FeatureCrabboxSync | AWS、Azure、Hetzner等 | 支持Crabbox专用同步（rsync优化） |
| FeatureArchiveSync | Cloudflare、CloudRunSandbox等 | 支持归档同步 |
| FeatureDesktop | AWS、Azure、LocalContainer、Parallels | 支持桌面环境（VNC/RDP） |
| FeatureBrowser | AWS、Azure、LocalContainer | 支持浏览器自动化 |
| FeatureCode | AWS、Azure | 支持web code editor（VS Code Web） |
| FeatureTailscale | AWS、Azure、GCP、Hetzner | 支持Tailscale VPN |
| FeatureCheckpoint | AWS、LocalContainer、Daytona、Azure | 支持工作区快照 |
| FeatureFork | LocalContainer、Daytona | 支持从快照fork新实例 |
| FeaturePauseResume | Cloudflare、AWSLambdaMicroVM | 支持暂停/恢复（节省成本） |
| FeatureMCP | CUA | 支持MCP attachments |

### 1.5 完整Provider列表（80+）

#### SSHLease类（~50个）

| Provider | 别名 | 目标OS | 类映射 | 特性 |
|----------|------|--------|--------|------|
| aws | - | Linux/Windows/macOS | 6级×3架构 | SSH+Sync+Desktop+Browser+Code+Checkpoint+Fork |
| azure | - | Linux/Windows | 多类 | SSH+Sync+Desktop+Browser+Code+Tailscale+Checkpoint |
| gcp | google, google-cloud | Linux | 多类 | SSH+Sync+Tailscale |
| hetzner | - | Linux | 多类 | SSH+Sync+Desktop+Browser+Code+Tailscale |
| digitalocean | - | Linux | 标准 | SSH+Cleanup |
| linode | - | Linux | 标准 | SSH+Cleanup |
| hostinger | - | Linux | 标准 | SSH |
| proxmox | - | Linux | 标准 | SSH+Cleanup+Checkpoint+Fork |
| xcp-ng | - | Linux | 标准 | SSH+Cleanup+Checkpoint+Fork |
| incus | - | Linux | 标准 | SSH+Checkpoint |
| firecracker | - | Linux | 标准 | SSH+Cleanup+Checkpoint |
| parallels | - | Linux/macOS/Windows | 标准 | SSH+Desktop+Checkpoint+Fork |
| ssh | static, static-ssh | Linux/macOS/Windows | 无 | SSH |
| local-container | docker, container, local-docker | Linux | 无 | SSH+Sync+Desktop+Browser+CacheVolume+Checkpoint+Fork |
| apple-container | apple, applecontainer | Linux | 标准 | SSH+Cleanup |
| apple-machine | applemachine | Linux | 标准 | SSH+Cleanup+Checkpoint+Fork |
| apple-vm | applevm | Linux ARM64 | 标准 | SSH+Cleanup+Checkpoint+Fork |
| exe-dev | exe, exedev | Linux | 标准 | SSH |
| kubevirt | kubernetes-vm | Linux | 标准 | SSH |
| external | exec-provider | Linux | 标准 | 自定义 |
| namespace-devbox | namespace, namespace-devboxes | Linux | 标准 | SSH |
| namespace-instance | namespace-compute | Linux | 标准 | SSH |
| semaphore | sem | Linux | 标准 | SSH |
| sprites | sprites | Linux | 标准 | SSH |
| tenki | tenki | Linux | 标准 | SSH |
| coder | coder | Linux | 标准 | SSH |
| daytona | daytona | Linux | 标准 | SSH+Checkpoint+Fork |
| morph | morph | Linux | 标准 | SSH+Checkpoint+Fork |
| runpod | run-pod, runpodio | Linux | 标准 | SSH |
| ascii-box | ascii, asciibox | Linux | 标准 | SSH |
| scaleway | - | Linux | 标准 | SSH |
| ovh | - | Linux | 标准 | SSH |
| vultr | - | Linux | 标准 | SSH |
| vast | - | Linux | 标准 | SSH |
| nebius | - | Linux | 标准 | SSH |
| railway | - | Linux | 标准 | SSH |
| tensorlake | - | Linux | 标准 | SSH |
| mxc | - | Linux | 标准 | SSH |
| sealosdevbox | - | Linux | 标准 | SSH |
| opencomputer | - | Linux | 标准 | SSH |
| smolvm | - | Linux | 标准 | SSH |
| hyperv | - | Windows | 标准 | SSH |
| windowssandbox | - | Windows | 标准 | SSH |

#### DelegatedRun类（~15个）

| Provider | 目标 | 运行环境 | 特性 |
|----------|------|----------|------|
| cloudflare | Linux | Workers + Durable Object | ArchiveSync+Cleanup+RunSession |
| cloudflare-sandbox | Linux | Workers Sandbox | ArchiveSync+Cleanup+RunSession+MCP |
| cloudflare-dynamic-workers | Linux | Workers | ArchiveSync+Cleanup+RunSession |
| cloud-run-sandbox | Linux | Google Cloud Run | ArchiveSync+Cleanup+RunSession |
| aws-lambda-microvm | Linux ARM64 | Lambda Firecracker | ArchiveSync+Cleanup+PauseResume+RunSession |
| code-sandbox | Linux | CodeSandbox API | ArchiveSync+Cleanup+RunSession |
| agentsandbox | Linux | AgentSandbox | ArchiveSync+Cleanup+RunSession |
| anthropic-sandbox-runtime | Linux | Anthropic Sandbox | ArchiveSync+Cleanup+RunSession |
| cubesandbox | Linux | CubeSandbox | ArchiveSync+Cleanup+RunSession |
| dockersandbox | Linux | Docker | ArchiveSync+Cleanup+RunSession |
| fastapicloud | Linux | FastAPI Cloud | ArchiveSync+Cleanup+RunSession |
| vercel-sandbox | Linux | Vercel | ArchiveSync+Cleanup+RunSession |
| upstashbox | Linux | Upstash | ArchiveSync+Cleanup+RunSession |
| wandb | Linux | Weights & Biases | ArchiveSync+Cleanup+RunSession |
| crownest | Linux | Crownest | ArchiveSync+Cleanup+RunSession |

#### ServiceControl类（~3个）

| Provider | 目标 | 说明 |
|----------|------|------|
| cua | Linux/macOS/Windows | Computer Use v2 bridge，与OpenClaw主仓集成 |
| boxd | Linux | 本地box daemon |
| superserve | Linux | 本地supervised service |

### 1.6 新增Provider模板

每个新Provider需实现以下文件骨架：

```
internal/providers/<new>/
├── provider.go      # 注册、Spec、类映射、实例类型选择
├── backend.go       # 核心后端（SSHLeaseBackend / DelegatedRunBackend）
├── core.go          # 平台特定类型与辅助逻辑
├── flags.go         # CLI参数注册与解析
├── client.go        # API/SDK客户端
├── sync.go          # 可选：同步逻辑
├── claims.go        # 可选：claim处理
├── doctor.go        # 可选：健康检查
└── *_test.go        # 单元测试
```

## 2. 三大集成枢纽对接细节

### 2.1 CUA Bridge（Computer Use v2 桥接）

#### 2.1.1 架构位置
- Crabbox侧：`internal/providers/cua/`
- OpenClaw主仓侧：`extensions/cua-computer/`

#### 2.1.2 核心接口

| 接口/类型 | 位置 | 作用 |
|-----------|------|------|
| `bridge.go` | Crabbox cua provider | 与OpenClaw cua-computer extension的双向通信 |
| `backend.go` | Crabbox cua provider | 实现ServiceControl backend |
| `claims.go` | Crabbox cua provider | CUA lease claim管理 |
| `doctor.go` | Crabbox cua provider | CUA环境健康检查 |
| `doctor_status.go` | Crabbox cua provider | 状态机与诊断 |

#### 2.1.3 对接协议

```
OpenClaw主仓 (cua-computer extension)
    ↓ MCP driver client (stdio JSON-RPC)
Crabbox CLI (cua provider)
    ↓ ServiceControl backend
本地/远程 CUA 运行时
```

#### 2.1.4 关键流程

1. **初始化**：OpenClaw通过`cua-computer` extension启动CUA provider
2. **MCP握手**：通过stdio JSON-RPC建立driver session（`CuaMcpDriverSession`）
3. **Claim绑定**：Crabbox cua provider创建lease claim，绑定到CUA运行时
4. **任务执行**：OpenClaw发送GUI自动化任务，通过MCP driver转发到CUA
5. **结果回传**：CUA执行结果通过JSON-RPC回传，Crabbox记录为run artifact

#### 2.1.5 可二次开发点

| 方向 | 文件 | 说明 |
|------|------|------|
| 新增CUA capability | `cua/flags.go` | 扩展CUA provider配置项 |
| 自定义claim策略 | `cua/claims.go` | 修改CUA lease claim的生命周期 |
| 扩展doctor检查 | `cua/doctor.go` | 添加CUA运行时的健康检查项 |
| 桥接其他Agent框架 | `cua/bridge.go` | 实现与OpenClaw以外的Agent框架通信 |

### 2.2 Fleet Cell Profile集成

#### 2.2.1 架构位置
- OpenClaw主仓：`packages/fleet/`
- Crabbox侧：`internal/cli/`（LeaseOptions/Config）

#### 2.2.2 数据模型映射

| OpenClaw Fleet | Crabbox CLI | 说明 |
|----------------|-------------|------|
| CellContainerProfile | LeaseOptions + Config | 容器/VM配置抽象 |
| image | Config.ServerType / Provider.Image | 镜像/实例类型 |
| runtime | Config.LocalContainer.Runtime | 容器运行时（Docker/Podman） |
| network | Config.Network / Tailscale | 网络配置 |
| hostPort | LeaseOptions.Publish | 端口映射 |
| memory | Config.LocalContainer.Memory | 内存限制 |
| cpus | Config.LocalContainer.CPUs | CPU限制 |
| diskSize | 无直接映射 | 通过provider class间接指定 |
| environment | LeaseOptions.Env / EnvAllow | 环境变量注入 |
| pidsLimit | 无直接映射 | 依赖容器运行时配置 |

#### 2.2.3 关键集成点

1. **端口分配**：OpenClaw的Fleet从`FLEET_BASE_PORT`（19100）起自动扫描，Crabbox的`Publish`字段映射为`-p`参数
2. **环境变量注入**：OpenClaw定义6个managed env keys（禁止覆盖），Crabbox通过`EnvAllow`白名单控制
3. **磁盘限制**：OpenClaw默认16GB/100万条目，Crabbox通过class profiles间接限制
4. **运行时抽象**：OpenClaw的Docker/Podman抽象对应Crabbox的`LocalContainer.Runtime`

#### 2.2.4 对接流程

```
OpenClaw Fleet (CellContainerProfile)
    ↓ 序列化（containerName/image/runtime/network/env）
Crabbox CLI (--provider local-container)
    ↓ Docker/Podman API
本地容器运行时
    ↓ SSH（localhost）
OpenClaw Gateway (WS 127.0.0.1:18789)
```

#### 2.2.5 可二次开发点

| 方向 | 文件 | 说明 |
|------|------|------|
| 自定义container profile | Fleet cell-profile docs | 扩展CellContainerProfile字段 |
| 新增runtime | Crabbox localcontainer provider | 添加新的容器运行时支持 |
| 环境变量策略 | LeaseOptions.EnvAllow | 修改环境变量注入规则 |
| 磁盘配额 | Crabbox flags | 添加磁盘大小限制参数 |

### 2.3 Artifacts流转

#### 2.3.1 架构位置
- OpenClaw主仓：`extensions/crabbox/`（artifacts_*.go）
- Crabbox侧：`internal/cli/artifacts_*.go`

#### 2.3.2 核心接口

| 接口/类型 | 作用 |
|-----------|------|
| `FeatureRunArtifacts` | Provider声明支持运行产物收集 |
| `FeatureRunDownloads` | Provider声明支持运行产物下载 |
| `DelegatedRunArtifactBackend` | 收集运行产物（CollectRunArtifacts） |
| `DelegatedRunDownloadBackend` | 下载单个文件（FetchRunFile） |
| `RunArtifact` | 产物元数据（path/size/type） |

#### 2.3.3 对接协议

```
OpenClaw (crabbox extension)
    ↓ crabbox artifacts collect --id <lease> --all --output <dir>
Crabbox Runner (远程)
    ↓ 收集产物（日志/报告/截图/覆盖率等）
OpenClaw Gateway
    ↓ 审批流（如需）
用户/审批人
```

#### 2.3.4 关键流程

1. **产物声明**：OpenClaw在`RunRequest`中通过`ArtifactGlobs`声明需要收集的产物模式
2. **远程收集**：Crabbox在远程runner上执行`artifacts collect`，匹配glob模式
3. **回传**：产物通过`FetchRunFile`流式下载到本地
4. **发布**：通过`artifacts publish`上传到S3/OSS等存储，生成PR评论链接

#### 2.3.5 可二次开发点

| 方向 | 文件 | 说明 |
|------|------|------|
| 自定义产物格式 | `artifacts.go` | 扩展RunArtifact类型 |
| 产物转换 | `artifacts_private_windows.go` | 添加Windows特定处理 |
| 发布后端 | `artifacts_publish.go` | 添加新的存储后端（如MinIO） |
| 产物验证 | 主仓crabbox extension | 添加产物内容校验逻辑 |

## 3. 总结

1. **Provider生态规模**：80+ provider覆盖从本地Docker到Cloudflare Workers、从AWS EC2到Apple Silicon VM的全场景
2. **接口设计哲学**：20+能力接口按需组合，避免胖接口强制实现，新增provider有明确模板
3. **三大集成枢纽**：
   - CUA Bridge：GUI自动化桥接，通过MCP JSON-RPC与OpenClaw cua-computer extension通信
   - Fleet Cell Profile：容器运行时配置映射，LeaseOptions ↔ CellContainerProfile双向转换
   - Artifacts流转：运行产物收集-回传-发布全链路，glob模式匹配+流式下载
4. **安全边界**：Provider级别的claim身份绑定、环境变量清洗、子进程权限隔离
