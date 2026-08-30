---
title: Crabbox Checkpoint系统深挖
summary: Crabbox checkpoint系统的完整架构：create/fork/restore/inspect/list生命周期，本地存储（checkpointStore + flock并发控制），Provider原生快照（AWS AMI/EBS/Azure/GCP/Hetzner/Parallels/Docker commit等13种），archive模式workspace.tar.gz，以及auth/security模型。
type: 方案
status: 有效
updated: 2026-08-29
---

# Crabbox Checkpoint系统深挖

## 1. Checkpoint系统概览

Crabbox的Checkpoint系统提供**工作区快照与恢复**能力，支持两种模式：
- **Native（原生）**：调用Provider原生快照API（AWS AMI、Azure Managed Image、Docker commit等）
- **Archive（归档）**：通过tar.gz打包远程工作区目录

### 1.1 核心类型

```go
type checkpointRecord struct {
    ID             string
    Kind           string  // recipe/archive/aws-ami/aws-ebs/azure/docker-commit等13种
    CreatedAt      string  // RFC3339
    LastUsedAt     string  // RFC3339
    ArchiveBytes   int64
    Native         struct {
        ImageID      string
        Kind         string
        Name         string
        State        string
        Region       string
        Metadata     map[string]string
        // ...
    }
    Repo struct {
        Root      string
        Name      string
        RemoteURL string
        Head      string
    }
}
```

## 2. Checkpoint生命周期

### 2.1 Create（创建快照）

```bash
crabbox checkpoint create --id <lease-id> [--name <name>] [--mode auto|native|archive] [--strategy auto|image|disk-snapshot]
```

**流程**：
1. 解析lease目标（`resolveNetworkLeaseTargetForRepo`）
2. 创建checkpoint记录（`newCheckpointRecord`），生成`chk_`前缀ID
3. 本地存储预留（`store.Reserve`）→ 创建目录 + 原子写入`checkpoint.json`
4. 根据`createKind`执行：
   - `recipe`：仅记录元数据，不归档
   - `native`（AMI/EBS/Azure/Docker commit等）：调用provider创建快照
   - `archive`：通过SSH执行`tar.gz`打包远程workdir
5. 更新记录（`store.Write`），包含provider返回的ImageID/State

### 2.2 List（列出快照）

```bash
crabbox checkpoint list [--verify] [--tree] [--forkable-only] [--provider parallels --id <vm>]
```

- 本地模式：遍历`~/.local/state/crabbox/checkpoints/`读取所有记录
- Provider原生模式：列出Parallels VM的snapshot树（支持`--tree`、`--forkable-only`）
- `--verify`：验证本地artifact和provider资源状态

### 2.3 Inspect（查看详情）

```bash
crabbox checkpoint inspect <checkpoint-id> [--verify]
```

输出：ID、Kind、Name、CreatedAt、LastUsedAt、Provider、Lease、Repo、Workdir、ArchiveBytes或Native资源信息

### 2.4 Fork（从快照创建新租约）

```bash
crabbox checkpoint fork <checkpoint-id> [--class <class>] [--count <n>] [--slug <name>]
```

**流程**：
1. 读取checkpoint记录
2. 根据Kind决定fork策略：
   - `archive`：恢复workspace.tar.gz到新租约
   - `docker-commit`：基于commit image创建新容器
   - `aws-ami/ebs`：基于AMI/snapshot创建新EC2实例
   - `parallels`：克隆snapshot创建新VM
3. 支持`--count`批量fork（并行创建）
4. 支持`--lease-id`固定租约ID（幂等性）

### 2.5 Restore（恢复到现有租约）

```bash
crabbox checkpoint restore <checkpoint-id> --id <lease-id>
```

- 仅支持`archive`类型
- Native类型需用`fork`创建新租约
- Docker commit类型提示用`fork`或`delete`

## 3. 本地存储系统

### 3.1 checkpointStore

```go
type checkpointStore struct {
    root string  // ~/.local/state/crabbox/checkpoints
}
```

**核心方法**：
- `Reserve(record)` → 创建目录（`0o700`权限）+ 原子写入`checkpoint.json`
- `Write(record)` → 更新记录（通过`flock`锁保证并发安全）
- `Read(id)` → 读取记录，验证ID一致性
- `List()` → 遍历目录，按`CreatedAt`倒序排列
- `Delete(id)` → 删除整个目录
- `withRecord(id, wait, action)` → 带锁的原子操作（`claimMutationMutex` + `flock`双锁）

### 3.2 并发控制

```go
func (s checkpointStore) withRecord(id string, wait bool, action func(checkpointRecord) error) error {
    lockPath := paths.Dir + ".lock"
    mu := claimMutationMutex(lockPath)
    if wait {
        mu.Lock()
    } else if !mu.TryLock() {
        return busy
    }
    lock := flock.New(lockPath, flock.SetPermissions(0o600))
    // ...
}
```

**设计要点**：
- `claimMutationMutex`：进程级锁（文件锁）
- `flock`：跨进程锁（POSIX advisory lock）
- 双锁机制防止并发修改冲突
- `wait=true`时阻塞等待，`wait=false`时尝试锁失败立即返回busy

## 4. Provider原生快照

### 4.1 支持的快照类型

| Kind | Provider | 策略 | 说明 |
|------|----------|------|------|
| aws-ami | AWS | image | EC2 AMI（Linux/Mac/Windows） |
| aws-ebs | AWS | disk-snapshot | EBS卷快照 |
| azure | Azure | image | 托管磁盘镜像 |
| azure-os | Azure | disk-snapshot | OS磁盘快照 |
| gcp | GCP | image | 机器镜像 |
| gcp-disk | GCP | disk-snapshot | 磁盘快照 |
| hetzner | Hetzner | snapshot | 服务器快照 |
| parallels | Parallels | snapshot | VM快照树 |
| docker-commit | LocalContainer | image | Docker镜像提交 |
| machine0 | Machine0 | image | Machine0专用 |
| daytona | Daytona | snapshot | Daytona快照 |
| incus | Incus | image | Incus镜像 |

### 4.2 策略选择

```go
const (
    checkpointStrategyAuto         = "auto"
    checkpointStrategyImage        = "image"
    checkpointStrategyDiskSnapshot = "disk-snapshot"
)
```

- `auto`：根据provider和目标OS自动选择
- `image`：创建完整机器镜像（AMI/Managed Image）
- `disk-snapshot`：仅快照磁盘（EBS Snapshot/Azure OS Disk）

### 4.3 接口定义

```go
type NativeCheckpointLifecycleProvider interface {
    NativeCheckpointWorkdir(req NativeCheckpointWorkdirRequest) string
    CreateNativeCheckpoint(ctx context.Context, req NativeCheckpointCreateRequest) (NativeCheckpointCreateResult, error)
    VerifyNativeCheckpoint(ctx context.Context, req NativeCheckpointResourceRequest) (NativeCheckpointVerifyResult, error)
    DeleteNativeCheckpoint(ctx context.Context, req NativeCheckpointResourceRequest) error
}

type NativeCheckpointForkProvider interface {
    ApplyNativeCheckpointForkConfig(req NativeCheckpointForkRequest) error
}
```

## 5. Auth/Security模型

### 5.1 登录流程

```bash
crabbox login --url https://broker.example.com [--provider aws|azure|hetzner] [--no-browser]
```

**两种方式**：
1. **GitHub OAuth**（默认）：
   - 本地启动loopback listener（127.0.0.1:0）
   - 打开浏览器跳转GitHub OAuth授权页
   - 回调到本地loopback，携带`confirm_<32hex>`确认码
   - CLI轮询broker获取token
   - 写入config文件（`~/.config/crabbox/config.json`）

2. **Token Stdin**：
   ```bash
   crabbox login --url https://broker.example.com --token-stdin < token.txt
   ```

### 5.2 安全设计

| 设计 | 实现 |
|------|------|
| OAuth回调验证 | 仅接受`confirm_<32hex>`格式，长度校验 |
| 重定向URI检查 | `brokerLoginRedirectOriginAllowed`防止open redirect |
| GitHub URL校验 | 强制`https://github.com/login/oauth/authorize` |
| Loopback安全 | `127.0.0.1:0`随机端口，5秒超时，`no-store`缓存头 |
| Token存储 | 本地config文件，broker URL + provider + token |
| Config权限 | 目录`0o700`，文件`0o600` |

### 5.3 配置存储

```go
type Config struct {
    Coordinator         string
    BrokerMode          BrokerMode
    CoordinatorToken    string
    Provider            string
    TargetOS            string
    // ...
    credentialProvenance credentialProvenance
}
```

- `credentialProvenance`：跟踪所有凭证来源（env/file/param），用于审计和redact
- `writeBrokerLogin`：原子写入config（`writeStateFileAtomic`）
- `redactedConfigURL`：输出时脱敏URL中的凭证

## 6. 与OpenClaw主仓的集成

### 6.1 CUA Provider

```go
type Provider struct{}
func (Provider) Spec() core.ProviderSpec {
    return core.ProviderSpec{
        Name:   "cua",
        Family: "cua",
        Kind:   core.ProviderKindServiceControl,  // 不是SSHLease
        Targets: []core.TargetSpec{
            {OS: core.TargetLinux},
            {OS: core.TargetMacOS},
            {OS: core.TargetWindows, WindowsMode: core.WindowsModeNormal},
        },
        Features: core.FeatureSet{},  // 无租约特性
    }
}
```

### 6.2 Bridge机制

```
OpenClaw cua-computer extension
    ↓ MCP driver client (stdio JSON-RPC)
Crabbox cua provider (ServiceControl)
    ↓ bridge.go
本地 CUA 运行时
```

**关键文件**：
- `cua/bridge.go`：与OpenClaw通信的bridge实现
- `cua/backend.go`：ServiceControl backend（无SSH）
- `cua/claims.go`：CUA lease claim管理
- `cua/doctor.go`：CUA环境健康检查

## 7. 可二次开发点

| 方向 | 文件 | 说明 |
|------|------|------|
| 新增Native快照类型 | `checkpoint.go` + provider backend | 实现`NativeCheckpointLifecycleProvider`接口 |
| 自定义archive策略 | `checkpoint.go` | 修改`createCheckpointArchive`逻辑 |
| 并发控制增强 | `checkpoint_store.go` | 调整`withRecord`锁策略 |
| OAuth扩展 | `auth.go` | 添加非GitHub的OAuth provider |
| 凭证存储扩展 | `auth.go` | 添加keychain/secret service集成 |

## 8. 核心结论

1. **Checkpoint是Crabbox的核心竞争力**：提供跨Provider的统一快照接口，支持本地archive和原生快照两种模式
2. **并发安全设计完善**：`flock` + `claimMutationMutex`双锁机制，支持并发读写和原子操作
3. **Provider原生快照13种**：覆盖AWS/Azure/GCP/Hetzner/Parallels/Docker/Daytona/Incus等主流平台
4. **Auth模型简洁**：GitHub OAuth + Token Stdin，本地config存储，broker集中管理凭证
5. **与OpenClaw深度集成**：CUA provider通过ServiceControl bridge连接，实现GUI自动化任务的调度
