---
title: Crabbox prewarm/watch/shard命令与CUA provider深挖
summary: 深挖Crabbox的prewarm预热机制、watch文件监听自动重跑、shard并行分片执行，以及CUA provider的实现细节。
type: 报告
status: 有效
updated: 2026-08-29
---

# Crabbox prewarm/watch/shard命令与CUA provider深挖

## 1. prewarm 预热机制

`prewarm` 是 Crabbox 的**预热命令**，核心目标是提前准备好一个 lease，使其可用于后续快速执行。它整合了三个阶段：warmup（创建 lease）、hydration（预填充环境）、probe（验证就绪）。

### 1.1 命令入口与参数

- 入口：`prewarmWithPoolFillClaim`（支持 pool fill claim 模式）
- 关键参数：
  - `--no-hydrate`：跳过 Actions hydration
  - `--github-runner`：注册 GitHub self-hosted runner
  - `--repo/--workflow/--job/--ref`：GitHub Actions 目标
  - `--wait-timeout`：等待 hydration 超时（默认 20 分钟）
  - `--keep-alive-minutes`：runner 保活时间（默认 90 分钟）
  - `--probe-command`：验证 lease 就绪的 shell 命令
  - `--pool/--pool-compatibility-key/--pool-identity-file/--pool-cache-compatibility`：ready pool 注册
  - `--dry-run`：只打印计划不执行
  - `--reclaim`：为当前 repo 认领 lease
  - `--timing-json`：输出耗时 JSON

### 1.2 执行流程

```
prewarm
  ├── warmup (创建 lease，追加 --keep=true)
  ├── hydration (Actions hydration，仅非 DelegatedRun)
  ├── probe (执行验证命令)
  └── pool registration (注册到 ready pool)
```

**warmup 阶段**：调用 `warmupWithLeaseObserver` 创建 lease，解析 lease ID，验证 lease 身份一致性。

**hydration 阶段**：
- DelegatedRun provider：hydration 由 provider 自行处理（`provider-owned`）
- SSHLease provider：调用 `actionsHydrate` 执行 GitHub Actions workflow
- 失败时自动清理 lease（`releasePrewarmLeaseAfterFailure`），超时 2 分钟

**probe 阶段**：通过 `runCommand` 执行用户提供的验证命令，使用 `--no-sync --no-hydrate --shell` 参数。

**pool 注册阶段**：调用 `registerPrewarmedLeaseInReadyPool`，向 coordinator 注册 lease，支持 typed identity 和 cache compatibility。

### 1.3 失败清理机制

```go
func (a App) releasePrewarmLeaseAfterFailure(...) {
    // 支持 ReleaseLeaseTargetRefresher 的 backend：2 分钟超时释放
    // 否则通过 Resolve(ID, ReleaseOnly=true) 获取 lease 后释放
    // 释放失败输出 warning，提示手动 crabbox stop
}
```

### 1.4 provider 透传参数

`prewarmProviderPassthroughArgs` 会过滤出 provider 专属参数（排除 creation-only flags），传递给后续 warmup/hydrate/probe 命令。

---

## 2. watch 文件监听自动重跑

`watch` 是 Crabbox 的**文件监听+自动重跑**命令，基于 `fsnotify` 实现，在 lease 上持续运行命令，当本地代码变更时自动同步并重新执行。

### 2.1 核心特性

- **基于 fsnotify**：监听本地文件系统事件
- **Git index 优化**：监听 `.git/index` 变化，快速感知 git 操作
- **Debounce**：默认 250ms 静默期，合并批量变更
- **Idle Exit**：默认等于 lease idle timeout，无变更时自动退出
- **Run 队列**：运行中时最多 pending 1 次重跑

### 2.2 命令参数

- `--id`：现有 lease ID
- `--keep`：退出时保留 lease
- `--reclaim`：为当前 repo 认领 lease
- `--preset`：配置预设
- `--debounce`：debounce 时长（默认 250ms）
- `--idle-exit`：无变更退出时间（默认等于 idle timeout）
- `--` 后接要执行的命令

### 2.3 后端限制

`watchBackendGate` 要求 provider 必须：
1. 实现 `SSHLeaseBackend`
2. 具备 `FeatureCrabboxSync` 特性

否则返回错误提示使用 `crabbox run`。

### 2.4 watchSession 状态机

```go
type watchSession struct {
    root           string
    leaseID        string
    debounce       time.Duration
    idleExit       time.Duration
    excludes       SyncExcludeRules
    trackedRegular map[string]struct{}
    indexRegular   map[string]struct{}
    pathScope      watchPathScope
    watcher        *fsnotify.Watcher
    paths          map[string]watchPathState
}
```

**运行循环**：
1. 初始启动一次 run
2. 监听 fsnotify 事件
3. Debounce timer 到期后 `qualifyBatch` 过滤有效变更
4. 若正在运行则 pending，否则启动新 run
5. Run 完成后检查 pending，若有则继续
6. Idle timer 到期且无运行则退出

### 2.5 文件过滤与 Git 集成

- `watchFilterSourceFiles`：`.crabboxignore`、`crabbox.yaml` 变更会重新加载 sync 配置
- `watchGitIndexBatchKey`：Git index 变化触发全量检查
- `qualifyBatch`：综合 `.crabboxignore`、`git ls-files`、`git check-ignore`、`sync includes` 过滤
- `trackedRegularPathSetWithCachedDeletions`：缓存已删除路径，避免重复检查

### 2.6 路径保护机制

`watchPathScope` 保护被跟踪文件的父目录：
```go
protectedTrackedAncestors: 即使目录被排除规则过滤，只要包含被跟踪文件，仍监听其父目录事件
```

---

## 3. shard 并行分片执行

`shard` 是 Crabbox 的**并行分片执行**命令，从一个 checkpoint fork 出多个 lease，并行运行命令并合并 JUnit 结果。

### 3.1 核心参数

- `--count <n>`：分片数量（至少 1）
- `--from <checkpoint-id>`：fork 来源 checkpoint
- `--fail-fast`：第一个失败则取消剩余分片
- `--keep`：保留 forked leases
- `--quiet`：抑制分片输出
- `--json`：JSON 格式输出
- `--dry-run`：显示计划不执行
- `--workdir`：远程恢复目录
- `--clear`：恢复前清空目录（默认 true）
- `--reclaim`：为当前 repo 认领
- `--fail-on-test-failures`：JUnit 失败时非零退出
- `--junit`：指定 JUnit XML 路径
- `--results-auto`：自动扫描常见 JUnit 路径

### 3.2 执行流程

```
shard
  ├── 读取 checkpoint (store.Read)
  ├── 验证 checkpoint 类型 (archive 或 native image)
  ├── 并发 provision (provisionCheckpointFork)
  │     └── 每个分片 fork 一个 lease
  ├── 并发执行 runCommand (带 --index/--total/--lease/--slug 占位符)
  └── 合并结果 (shardVerdict)
        ├── 合并 JUnit 结果
        ├── 生成表格/JSON
        └── 计算退出码
```

### 3.3 分片命令占位符

`checkpointForkRunCommand` 支持以下占位符：
- `{{index}}`：当前分片索引（从 1 开始）
- `{{total}}`：总分片数
- `{{lease}}`：当前 lease ID
- `{{slug}}`：当前 lease slug

### 3.4 结果合并与 verdict

```go
type shardResult struct {
    Index    int
    LeaseID  string
    RunID    string
    ExitCode int
    Recorded bool
    Canceled bool
    Results  *TestResultSummary
    Err      error
}
```

**失败分类**：
- `commandFailed`：Recorded && ExitCode != 0 && !Canceled
- `infraFailed`：!Recorded && !Canceled && (Err != nil || LeaseID == "")
- `failed`：commandFailed || infraFailed

**verdict 逻辑**：
1. 若有 infra failure → exit 7
2. 若有 command failure → 若所有分片相同退出码则使用该码，否则 exit 1
3. 若有 canceled → exit 130
4. 若 `--fail-on-test-failures` 且 JUnit 有 failures/errors → exit 1
5. 否则 exit 0

### 3.5 输出格式

**表格格式**：
```
SHARD  LEASE         RUN          EXIT  TESTS  FAIL  ERR  SKIP  TIME
1/3    lease-xxx     run-xxx      0     120    0     0    0     1.2s
```

**JSON 格式**：
```json
{
  "checkpoint": "cp-xxx",
  "count": 3,
  "shards": [...],
  "merged": {"tests": 360, "failures": 0, ...},
  "wallMs": 3500
}
```

---

## 4. CUA Provider

CUA（Crabbox Unified Agent）是 Crabbox 的**本地服务控制** provider，Kind 为 `ProviderKindServiceControl`，通过 bridge 客户端与本地 CUA 服务通信。

### 4.1 基本特性

- **Family**: `cua`
- **Kind**: `ProviderKindServiceControl`（非 SSHLease / DelegatedRun）
- **Targets**: Linux、macOS、Windows（Normal 模式）
- **Features**: 空（无特殊特性）
- **Coordinator**: `CoordinatorNever`
- **ClassDisposition**: `ProviderClassDispositionUnmapped`

### 4.2 后端能力

| 方法 | 支持状态 | 说明 |
|------|---------|------|
| `Warmup` | ❌ | 返回 `provisioningUnsupported()` |
| `Run` | ❌ | 返回 `mutationUnsupported()` |
| `List` | ✅ | 列出 sandbox 和 lease claims |
| `Status` | ✅ | 查询 sandbox 状态，支持 wait |
| `Stop` | ❌ | 返回 `mutationUnsupported()` |
| `Cleanup` | ❌ | 返回 `mutationUnsupported()` |

### 4.3 List 实现

`List` 方法：
1. 调用 `bridgeClient.ListSandboxes` 获取远程 sandbox 列表
2. 读取本地 lease claims（`listCUALeaseClaims`）
3. 按 sandbox name 关联 claims
4. 验证 claim ownership（`validateSandboxOwnership`）
5. 生成 `LeaseView`，标记 `claimed`、`claim_state`、`experimental`

### 4.4 Status 实现

`Status` 方法：
1. 解析标识符（sandbox ID / lease ID / slug）
2. 若已 claimed，通过 claim 获取 sandbox name
3. 轮询 `bridgeClient.GetSandbox`（默认 5 分钟超时）
4. 标准化状态：`running/ready/started/active` → ready；`terminated/stopped/failed/error/aborted/killed/deleted/destroyed` → terminal
5. 映射 OS：`ubuntu/debian/linux` → linux；`darwin/mac/macos` → macos；`win/windows` → windows

### 4.5 定位与限制

CUA provider 是一个**只读管理接口**，用于查看和管理本地 CUA 服务中的 sandbox。它：
- 不支持创建/运行/停止 lease
- 不支持 warmup 和 run pipeline
- 不支持 ready pool
- 仅用于 List 和 Status 查询
- 标记为 `experimental`

---

## 5. 总结与剩余可挖方向

### 5.1 本轮深挖结论

| 组件 | 类型 | 核心价值 |
|------|------|---------|
| prewarm | 预热命令 | 整合 warmup + hydration + probe + pool registration，支持 GitHub Actions 集成 |
| watch | 监听命令 | 基于 fsnotify 的文件变更监听，自动重跑，支持 debounce 和 idle exit |
| shard | 并行命令 | 从 checkpoint fork 并行执行，合并 JUnit 结果，支持 fail-fast 和 JSON 输出 |
| CUA provider | ServiceControl | 本地 sandbox 管理，只读接口，bridge 通信 |

### 5.2 剩余可挖方向

1. **checkpoint 系统**（2158 行）：archive 创建、native image fork、checkpoint store、checkpoint fork provision
2. **其他 provider**：Azure、GCP、Hetzner、Proxmox、Parallels 等 provider 的具体实现
3. **coordinator 系统**：ready pool 的 typed identity、cache compatibility、registration 协议
4. **actions hydration**：GitHub Actions runner 注册、workflow 触发、keep-alive 机制
5. **bridge 客户端**：CUA bridge 的 RPC 协议、sandbox 生命周期管理
6. **Windows 支持**：`windows_desktop_launcher_service`、`adapter_socket_windows`、`controller_platform_windows`
7. **WebVNC**：`webvnc_local`、`webvnc_process_*`、浏览器内 VNC 实现
8. **Pond/Mesh 系统**：多租户网络隔离、mesh 网络、bridge doctor
