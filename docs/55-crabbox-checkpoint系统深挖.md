---
title: Crabbox Checkpoint系统深挖
summary: 深挖Crabbox的checkpoint系统完整生命周期（create/fork/restore/inspect/list/delete）、checkpointStore本地存储、Provider原生快照（AWS AMI/EBS、Azure OS Disk、GCP、Hetzner、Parallels、Docker commit）、archive模式workspace.tar.gz、auth/security模型。
type: 报告
status: 有效
updated: 2026-08-29
---

# Crabbox Checkpoint系统深挖

## 1. 系统概述

Checkpoint 是 Crabbox 的**状态持久化与快照系统**，用于保存远程执行环境的精确状态，支持后续快速恢复（fork）或复用。它提供了三种主要模式：

1. **Archive 模式**：将远程工作目录打包为 `workspace.tar.gz`，轻量但需要 restore 时重建环境
2. **Native 快照模式**：调用云厂商原生快照能力（AWS AMI/EBS、Azure OS Disk、GCP Machine Image、Hetzner Snapshot、Parallels Snapshot、Docker commit），保留完整系统状态
3. **Recipe 模式**：仅记录元数据，不实际创建快照

### 1.1 核心设计原则

- **Provider 中立**：统一抽象层屏蔽不同云厂商的快照 API 差异
- **可验证性**：每个 checkpoint 包含完整的元数据和审计信息，支持 `verify` 操作
- **可 fork 性**：从 checkpoint 创建新 lease 时支持多分片并行 fork
- **安全性**：daemon identity 绑定、scope 验证、标签一致性检查

---

## 2. Checkpoint 生命周期

### 2.1 完整生命周期图

```
create → inspect → fork → restore → delete
  ↓        ↓        ↓       ↓        ↓
记录快照  查看详情  创建分支  恢复快照  删除快照
```

### 2.2 create（创建）

**入口**：`checkpointCreate`

**核心流程**：
1. 解析参数（provider、mode、strategy、workdir 等）
2. 解析 lease target（通过 `resolveLeaseTargetWithRequestConfig`）
3. 认领 lease（`claimResolvedLeaseTargetForRepoAndRegister`）
4. 创建 checkpoint record（`newCheckpointRecord`）
5. 调用 store.Reserve 预留目录
6. 根据 mode 创建快照：
   - **recipe**：仅记录元数据
   - **native**：调用 provider 原生快照 API
   - **archive**：打包 workspace.tar.gz
7. 写入元数据（`store.Write`）

**关键参数**：
- `--mode auto|native|archive`：创建模式
- `--strategy auto|image|disk-snapshot`：native 模式策略
- `--no-reboot`：创建快照时是否重启实例（默认 true）
- `--wait`：等待快照可用
- `--wait-timeout`：等待超时（默认 45 分钟）
- `--recipe-only`：仅记录元数据不创建快照

**Native 快照创建驱动**：

```go
type checkpointNativeCreateDriver interface {
    Create(context.Context, checkpointNativeCreateRequest) (CoordinatorImage, error)
}
```

三种实现：
1. `directAWSAMICheckpointDriver`：直接创建 AWS AMI
2. `directAzureOSDiskCheckpointDriver`：直接创建 Azure OS Disk Snapshot
3. `coordinatorCheckpointDriver`：通过 Coordinator 创建（brokered 模式）

### 2.3 list（列表）

**入口**：`checkpointList`

**核心功能**：
1. 列出本地 checkpoint 记录（`store.List`）
2. 支持 Parallels 快照树形展示（`checkpointListParallelsSnapshots`）
3. 验证模式（`--verify`）：检查本地 artifacts 和 provider 资源状态
4. 支持 JSON 输出

**输出示例**：
```
chk_abc123 kind=workspace-archive name="my-checkpoint" repo=myproject lease=cbx_xxx bytes=2.3GB created=2026-08-29 last_used=2026-08-29
```

### 2.4 inspect（查看详情）

**入口**：`checkpointInspect`

**核心功能**：
1. 读取 checkpoint 元数据（`store.Read`）
2. 显示详细信息（ID、kind、name、创建时间、最后使用时间、provider、lease、workdir 等）
3. 验证模式（`--verify`）：检查 provider 资源状态，输出 audit 信息
4. 支持 JSON 输出

**输出示例**：
```
id=chk_abc123
kind=aws-ami
name=my-checkpoint
created=2026-08-29T10:00:00Z
last_used=2026-08-29T12:00:00Z
provider=aws
lease=cbx_xxx
repo=myproject
head=abc123
server_type=c7g.large
workdir=/home/user/myproject
resource=ami-xxx
resource_name=crabbox-myproject-cbx_xxx-20260829-100000
resource_state=available
region=us-east-1
strategy=image
no_reboot=true
```

### 2.5 fork（分支创建）

**入口**：`checkpointFork`

**核心流程**：
1. 读取 checkpoint record（`store.Read`）
2. 验证 checkpoint 类型（archive 或 native）
3. 加载 provider 后端
4. 循环创建 lease（`provisionCheckpointFork`）：
   - 调用 `sshBackend.Acquire` 创建新 lease
   - 对于 native checkpoint：应用 fork config（`applyNativeCheckpointForkConfig`）
   - 对于 archive：restore archive 到新 lease
5. 记录使用（`recordCheckpointUse`）
6. 可选执行 run command（`runCheckpointForkCommand`）

**关键特性**：
- 支持 `--count` 并行创建多个 fork
- 支持 `--lease-id` 指定固定 lease ID（幂等性）
- 支持 `--dry-run` 预览
- 支持占位符扩展：`{{index}}`、`{{total}}`、`{{lease}}`、`{{slug}}`

**Fork 结果结构**：
```go
type checkpointForkResult struct {
    CheckpointID string `json:"checkpointId"`
    LeaseID      string `json:"leaseId"`
    Slug         string `json:"slug"`
    Provider     string `json:"provider"`
    Workdir      string `json:"workdir"`
}
```

### 2.6 restore（恢复）

**入口**：`checkpointRestore`

**核心流程**：
1. 读取 checkpoint record
2. 对于 Parallels：调用 `SwitchSnapshot` 切换快照
3. 对于 Docker commit：提示使用 fork
4. 对于 VM image：提示使用 fork
5. 对于 archive：
   - 解析 lease target
   - 清理远程 workdir（可选）
   - 上传 archive（`restoreCheckpointArchive`）
   - 解压到 workdir

**关键参数**：
- `--workdir`：远程恢复目录
- `--clear`：恢复前清空目录（默认 true）

### 2.7 delete（删除）

**入口**：`checkpointDelete`

**核心流程**：
1. 对于 Parallels 快照：调用 `DeleteSnapshot`
2. 对于 recorded checkpoint：
   - 读取 record
   - 如果 native 且非 local-only：调用 provider 删除资源
   - 删除本地记录（`store.Delete`）

**关键特性**：
- 支持 `--local-only` 仅删除本地记录
- 支持 `--dry-run` 预览
- 对于 non-Crabbox 快照需要 `--yes` 确认

---

## 3. checkpointStore 本地存储

### 3.1 存储结构

```
~/.local/share/crabbox/checkpoints/
  └── chk_<id>/
      ├── checkpoint.json    # 元数据
      ├── workspace.tar.gz   # archive 模式快照
      └── chk_<id>.lock      # flock 锁文件
```

### 3.2 核心操作

**Reserve（预留）**：
```go
func (s checkpointStore) Reserve(record checkpointRecord) (checkpointRecord, checkpointPaths, error)
```
- 生成 checkpoint ID（`chk_` + 12 位十六进制）
- 创建目录（0o700 权限）
- 写入元数据
- 原子操作：失败时清理目录

**Write（写入）**：
```go
func (s checkpointStore) Write(record checkpointRecord) error
```
- 原子写入元数据（`writeStateFileAtomic`）
- 同步父目录（`syncCreatedClaimDirectoryParentsWithSync`）

**Read（读取）**：
```go
func (s checkpointStore) Read(id string) (checkpointRecord, checkpointPaths, error)
```
- 读取 `checkpoint.json`
- 反序列化
- 验证 ID 一致性

**withRecord（事务）**：
```go
func (s checkpointStore) withRecord(id string, wait bool, action func(checkpointRecord) error) error
```
- 使用 `flock` 文件锁
- 支持 wait 模式（阻塞等待锁）
- 非阻塞模式（TryLock）
- 锁在操作期间保持，防止并发修改

**List（列表）**：
```go
func (s checkpointStore) List() ([]checkpointRecord, error)
```
- 遍历目录
- 按创建时间倒序
- 忽略元数据未发布的目录

### 3.3 并发控制

```go
lock := flock.New(lockPath, flock.SetPermissions(0o600))
```

- 每个 checkpoint 目录有独立的 `.lock` 文件
- 锁权限 0o600（owner read/write）
- 支持 wait 和非阻塞两种模式
- 删除操作需要锁，防止并发访问时删除正在使用的 checkpoint

### 3.4 元数据格式

```json
{
  "id": "chk_abc123",
  "name": "my-checkpoint",
  "kind": "aws-ami",
  "createdAt": "2026-08-29T10:00:00Z",
  "lastUsedAt": "2026-08-29T12:00:00Z",
  "crabboxVersion": "2026.8.1",
  "provider": "aws",
  "leaseId": "cbx_xxx",
  "slug": "my-lease",
  "targetOS": "linux",
  "windowsMode": "",
  "desktop": false,
  "serverType": "c7g.large",
  "hostId": "",
  "workdir": "/home/user/myproject",
  "archivePath": "",
  "archiveBytes": 0,
  "native": {
    "provider": "aws",
    "imageId": "ami-xxx",
    "kind": "aws-ami",
    "name": "crabbox-myproject-cbx_xxx-20260829-100000",
    "state": "available",
    "region": "us-east-1",
    "accountId": "123456789",
    "project": "",
    "resource": "",
    "architecture": "x86_64",
    "snapshotIds": [],
    "direct": true,
    "strategy": "image",
    "noReboot": true,
    "metadata": {}
  },
  "repo": {
    "root": "/path/to/repo",
    "name": "myproject",
    "remoteUrl": "https://github.com/user/myproject",
    "head": "abc123",
    "baseRef": "main"
  }
}
```

---

## 4. Provider 原生快照实现

### 4.1 AWS AMI/EBS

**能力声明**：
```go
func (Provider) NativeCheckpointCapability(req core.NativeCheckpointRequest) (core.NativeCheckpointCapability, bool)
```

**策略决策矩阵**：
- Windows Normal 模式：仅支持 AMI（`CheckpointKindAWSAMI`）
- Linux/macOS + 无 Coordinator：仅支持 AMI（Direct）
- Linux/macOS + Coordinator：支持 AMI（brokered）或 EBS Snapshot
- 其他 OS：不支持

**Fork 配置**：
```go
func (Provider) ApplyNativeCheckpointForkConfig(req core.NativeCheckpointForkRequest) error
```
- AMI：设置 `cfg.AWSAMI`
- EBS：设置 `cfg.AWSSnapshot`
- Mac：设置 `cfg.HostID` 和 `cfg.AWSMacHostID`

**创建驱动**：`directAWSAMICheckpointDriver`
1. 验证源实例（`ValidateImageCheckpointSource`）
2. 准备源（`prepareNativeImageSource`：cloud-init clean + sync）
3. 创建 AMI（`CreateImageCheckpoint`）
4. 等待可用（`waitForDirectAWSImage`，15 秒轮询，超时 45 分钟）

### 4.2 Azure OS Disk

**快照限制**：
- 仅支持 OS Disk Snapshot（不支持 Managed Image）
- Windows 必须 deallocated（`--no-reboot=false`）
- 快照名称最大 80 字符

**创建驱动**：`directAzureOSDiskCheckpointDriver`
1. 生成快照名称（`azureOSDiskSnapshotName`）
2. 创建 OS Disk Snapshot（`CreateOSDiskSnapshot`）

**Fork 配置**：应用 `cfg.AzureOSDisk` 和 region

### 4.3 GCP

通过 Coordinator 创建：
- 支持 Machine Image（`CheckpointKindGCP`）
- 支持 Disk Snapshot（`CheckpointKindGCPDisk`）
- 需要 `--strategy image|disk-snapshot`

### 4.4 Hetzner

通过 Coordinator 创建：
- 仅支持 Snapshot（`CheckpointKindHetzner`）
- 策略固定为 `disk-snapshot`

### 4.5 Parallels

**快照限制**：
- 仅支持 powered-off VM（`poweroff` 状态）
- 快照必须是 forkable（非 linked clones）
- 支持 `--no-reboot=false` 自动停止 VM

**创建驱动**：`directParallelsCheckpointDriver`
1. 检查 VM 状态
2. 如运行中且 `no-reboot=false`，停止 VM
3. 创建快照（`CreateSnapshot`）
4. 验证快照状态（必须 `poweroff`）
5. 如之前停止了 VM，恢复运行

**Fork 配置**：应用 host ref（`applyParallelsHostRefConfig`）

### 4.6 Docker Commit

**实现**：`localcontainer/checkpoint.go`

**核心流程**：
1. 验证容器运行中
2. 验证 runtime 是 Docker（非 Podman）
3. 收集 scope 元数据（runtime/host/context/config/endpoint/daemonID）
4. 验证 workdir 不与 volume 冲突
5. 执行 `docker commit`：
   - 重置 lease labels（`checkpointResetLeaseLabelsChange`）
   - 设置 bootable command（`checkpointBootableCommandChange`）
6. 打 tag（`docker tag`）
7. 失败时清理（`docker rmi`）

**Scope 验证**：
```go
func validateCheckpointScope(ctx context.Context, scope checkpointScope) error
```
- Docker：验证 context endpoint 未变、daemon ID 未变
- Podman：验证 connection 存在、daemon ID 未变

**关键元数据**：
```go
checkpointMetadataRuntime  = "runtime"
checkpointMetadataHost     = "docker_host"
checkpointMetadataContext  = "docker_context"
checkpointMetadataConfig   = "docker_config"
checkpointMetadataEndpoint = "docker_endpoint"
checkpointMetadataDaemonID = "docker_daemon_id"
```

---

## 5. Archive 模式

### 5.1 创建流程

```go
func createCheckpointArchive(ctx context.Context, target SSHTarget, workdir, archivePath string) (int64, error)
```

1. 在远程创建临时目录
2. 打包 workdir 为 `workspace.tar.gz`（`tar czf`）
3. 计算大小
4. 原子移动到 checkpoint 目录

### 5.2 恢复流程

```go
func restoreCheckpointArchive(ctx context.Context, target SSHTarget, archivePath, checkpointID, workdir string, clear bool) error
```

1. 上传 archive 到远程
2. 如 `clear=true`，清空 workdir
3. 解压 `workspace.tar.gz` 到 workdir
4. 设置权限

### 5.3 特性

- **轻量**：仅包含工作目录内容
- **跨 provider**：可在不同 provider 间恢复
- **不包含系统状态**：恢复后需要重新安装依赖
- **适合 CI**：快速传递代码变更

---

## 6. Auth/Security 模型

### 6.1 认证方式

**本地存储保护**：
- checkpoint 目录权限 0o700（owner only）
- lock 文件权限 0o600（owner read/write）
- 原子写入防止并发破坏

**Provider 认证**：
- 继承 lease provider 的认证方式（AWS IAM、Azure Service Principal、GCP Service Account 等）
- 无额外认证层

### 6.2 Daemon Identity 绑定

```go
func checkpointDaemonID(ctx context.Context, scope checkpointScope) (string, error)
```

**Docker**：
```go
cmd := exec.CommandContext(ctx, runtimeName, "info", "--format", "{{.ID}}")
```

**Podman**：
```go
cmd := exec.CommandContext(ctx, runtimeName, "info", "--format", 
    `{{.Host.Hostname}}|{{.Store.GraphRoot}}|{{.Store.RunRoot}}|{{.Host.RemoteSocket.Path}}|{{.Host.Security.Rootless}}`)
sum := sha256.Sum256([]byte(identity))
return fmt.Sprintf("podman-%x", sum[:16]), nil
```

**验证逻辑**：
```go
func validateCheckpointScope(ctx context.Context, scope checkpointScope) error
```
- Docker：验证 context endpoint 未变、daemon ID 未变
- Podman：验证 connection 存在、daemon ID 未变
- 任何变更都会拒绝操作，防止误用

### 6.3 Scope 元数据溯源

```go
func checkpointScopeMetadataFromLabels(labels map[string]string) map[string]string
```

从 lease labels 中提取：
- `runtime`：容器 runtime（docker/podman）
- `host`：Docker host
- `context`：Docker context
- `config`：Docker config path
- `endpoint`：Docker endpoint
- `daemon_id`：Daemon identity

**Fork 时传递**：
```go
func checkpointForkMetadata(metadata map[string]string, image core.NativeCheckpointForkRecord) map[string]string
```
- 保留原始 scope 元数据
- 追加 fork image ID 和 name

### 6.4 标签一致性检查

```go
func (Provider) PrepareLeaseClaimEndpoint(existing core.LeaseClaim, provider, slug string, server core.Server, allowProviderMetadata bool) (core.Server, error)
```

AWS 特定检查：
- 不允许跨 provider 重写
- slug 和 lease ID 必须匹配
- `aws_key_pair_id` 和 `aws_account_id` 必须一致

---

## 7. 使用场景与最佳实践

### 7.1 CI/CD 场景

**使用 archive 模式**：
```bash
# 创建 checkpoint（archive）
crabbox checkpoint create --id lease-xxx --mode archive --name ci-cache

# fork 并运行测试
crabbox checkpoint fork chk_xxx --count 4 -- crabbox run -- pytest -n 4
```

**优势**：
- 跨 provider 可用
- 不依赖特定云厂商
- 适合传递代码变更

### 7.2 环境重建场景

**使用 native 快照**：
```bash
# 创建 AMI checkpoint
crabbox checkpoint create --id lease-xxx --mode native --strategy image

# fork 新实例
crabbox checkpoint fork chk_xxx -- crabbox run -- make test
```

**优势**：
- 保留完整系统状态
- 启动速度快（从快照启动）
- 适合复杂环境重建

### 7.3 本地开发场景

**使用 Docker commit**：
```bash
# 创建 Docker image checkpoint
crabbox checkpoint create --id lease-xxx --provider local-container --mode native

# fork 新容器
crabbox checkpoint fork chk_xxx -- crabbox run -- npm test
```

**优势**：
- 本地快速迭代
- 保留容器层变更
- 适合本地开发调试

---

## 8. 总结

### 8.1 核心价值

Checkpoint 系统是 Crabbox 的**状态持久化基石**，提供了：
1. **跨 session 状态保持**：lease 结束后状态不丢失
2. **快速环境重建**：从快照启动而非从零配置
3. **并行执行支持**：shard 从同一个 checkpoint fork 多个 lease
4. **跨 provider 移植**：archive 模式可在不同云厂商间迁移

### 8.2 技术亮点

| 特性 | 实现方式 | 价值 |
|------|---------|------|
| 原子写入 | `writeStateFileAtomic` + `flock` | 防止并发破坏 |
| Daemon identity | Docker ID / Podman SHA256 | 防止误用 |
| 多模式支持 | Archive/Native/Recipe | 灵活的场景适配 |
| Provider 抽象 | `NativeCheckpointDriver` 接口 | 统一不同云厂商 API |
| 并行 fork | `checkpointForkRecordOnce` + `sync.Once` | 支持大规模并行测试 |
| 标签一致性 | `PrepareLeaseClaimEndpoint` | 防止身份混淆 |

### 8.3 与 OpenClaw 的集成点

- **Fleet worker**：checkpoint 用于 worker 休眠唤醒（`docs/39-worker-hibernation`）
- **Crabbox 集成**：OpenClaw 通过 Crabbox CLI 调用 checkpoint（`docs/40-crabbox扩展与云沙箱集成`）
- **shard 命令**：从 checkpoint fork 并行执行测试（`docs/54-prewarm/watch/shard/CUA`）

---

## 9. 未深钻方向

1. **Coordinator 原生快照 API**：Coordinator 服务的 `CreateImage`/`WaitForImage` 协议细节
2. **AWS EBS 快照链**：EBS snapshot 的增量特性、成本优化、跨区域复制
3. **Azure OS Disk 快照**：Managed Disk 的 snapshot 限制、加密传递
4. **GCP Machine Image**：与 instance template 的关系、网络/ subnet 继承
5. **Hetzner Snapshot**：Hetzner Cloud 的快照 API、保留策略
6. **Parallels 快照树**：linked clones 的父子关系、存储效率
7. **archive 压缩算法**：tar.gz 的压缩级别、大文件处理、断点续传
8. **checkpoint 生命周期自动化**：过期清理、LRU 淘汰、使用统计
