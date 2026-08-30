---
title: Crabbox actions与job系统深挖
summary: 深挖Crabbox的GitHub Actions hydration集成（local hydration/remote runner双模式）、job repo-local任务编排（warmup→hydrate→run→stop生命周期）、workflow YAML解析与validation、actions hydration monitor与fingerprint invalidation
type: 方案
status: 有效
updated: 2026-08-29
---

# Crabbox actions与job系统深挖

## 1. Actions系统定位

Crabbox的actions系统负责将远程lease与GitHub Actions workflow集成，实现"hydrate a box"——在远程环境中执行GitHub Actions job，将workspace状态同步回本地或保持远程持续可用。

**两种hydration模式**：
1. **Local Hydration**（默认）：在远程lease上直接执行workflow的bash脚本，不经过GitHub Actions runner
2. **GitHub Runner Hydration**（`--github-runner`）：注册self-hosted runner到GitHub Actions，执行完整workflow

## 2. Actions Hydration流程

### 2.1 入口与参数
**文件**：`internal/cli/actions.go`（`actionsHydrate`）

**关键参数**：
- `--id`：lease id或slug
- `--workflow`：workflow文件路径或名称
- `--job`：job名称（默认hydrate）
- `--repo`：GitHub仓库owner/name
- `--ref`：git ref
- `--github-runner`：使用GitHub self-hosted runner
- `--wait-timeout`：等待hydration完成超时（默认20分钟）
- `--keep-alive-minutes`：keep job alive时间（默认90分钟）
- `--field`：workflow input key=value

### 2.2 Local Hydration流程

**步骤**：
1. `resolveLeaseTargetForActions`：解析lease target
2. `claimLeaseForRepoConfigIfUnchanged`：认领lease
3. `waitForSSHReady`：等待SSH就绪（2分钟超时）
4. `acquireWorkspaceOwner`：获取workspace owner（防止并发冲突）
5. `invalidateActionsHydrationWorkspaces`：使sync fingerprint失效
6. `syncLocalActionsWorkspace`：同步workspace到远程
   - 使用rsync（非archive sync）
   - 支持manifest-based同步
   - fingerprint invalidation
7. `prepareLocalActionsHydration`：准备hydration脚本
   - 解析本地workflow YAML（`.github/workflows/`）
   - 选择hydrate job（优先`hydrate` job名）
   - 生成远程执行脚本
8. `executeLocalActionsHydration`：
   - 将脚本上传到远程
   - 后台执行（WSL2前台执行）
   - 轮询等待完成
   - 读取hydration state marker

**Workflow YAML解析**：
```go
type localHydrateWorkflow struct {
    Name     string
    Jobs     map[string]localHydrateJob
}

type localHydrateJob struct {
    Steps []localHydrateStep
}

type localHydrateStep struct {
    Run              string
    Shell            string
    WorkingDirectory string
    Env              map[string]string
}
```

**限制**：
- 不支持job-level containers（`job.container`）
- 不支持job-level services
- 不支持reusable workflows的`uses`（仅支持本地step）
- 不支持`if`条件表达式

### 2.3 GitHub Runner Hydration流程

**步骤**：
1. `registerGitHubActionsRunnerOwned`：注册self-hosted runner
   - 在远程lease上启动runner服务
   - 注册到GitHub Actions
2. `dispatchGitHubActionsWorkflow`：触发workflow_dispatch
   - 验证workflow inputs（`crabbox_id`、`crabbox_runner_label`、`crabbox_keep_alive_minutes`为必填）
   - 过滤掉不存在的input fields
3. `waitForActionsHydration`：轮询等待完成
   - 读取hydration state marker
   - 验证job名称匹配
4. `ensureLocalActionsRunEnv`：确保本地运行环境

## 3. Job系统

### 3.1 JobConfig结构
```go
type JobConfig struct {
    Provider, Target, WindowsMode, Profile, Class string
    Architecture, ServerType, Market              string
    TTL, IdleTimeout                               time.Duration
    Desktop, Browser, Code                         *bool
    DesktopEnv, Network                            string
    Hydrate       JobHydrateConfig
    Actions       JobActionsConfig
    Shell         bool
    Command       string
    NoSync        bool
    SyncOnly      bool
    Checksum      *bool
    ForceSyncLarge bool
    JUnit         []string
    Label         string
    ArtifactGlobs []string
    Stop          string  // auto/always/success/failure/never
}
```

### 3.2 Job生命周期
**文件**：`internal/cli/job.go`（`jobRun`）

```
job run <name>
  ├── warmup（若未提供--id）
  │   └── crabbox warmup [lease flags] --keep=true
  ├── actions hydrate（若job.Hydrate.Actions且未--no-hydrate）
  │   └── crabbox actions hydrate --id <lease> [hydrate flags]
  ├── run
  │   └── crabbox run --id <lease> [run flags] -- <command>
  └── stop（根据stop policy）
      └── crabbox stop [routing flags] <lease>
```

**Stop Policy**：
- `auto`（默认）：创建lease时总是stop，复用lease时根据结果决定
- `always`：总是stop
- `success`：仅成功时stop
- `failure`：仅失败时stop
- `never`：永不stop

### 3.3 Dry Run模式
`--dry-run` 打印计划的crabbox命令序列，不执行：
```bash
# job myjob --dry-run
crabbox warmup --class beast --keep=true
crabbox actions hydrate --id <lease> --workflow .github/workflows/ci.yml
crabbox run --id <lease> -- pnpm test
crabbox stop <lease>
```

## 4. 关键安全设计

### 4.1 Actions Hydration安全
- **Workflow输入验证**：自动验证workflow声明的inputs，过滤未声明字段
- **Child Witness**：远程启动监控子进程，避免主进程阻塞
- **Fingerprint失效**：hydration前使sync fingerprint失效，确保重新sync
- **Workspace Owner**：acquireWorkspaceOwner防止并发修改

### 4.2 Job配置安全
- `NoSync`模式：跳过sync，用于仅执行远程命令
- `SyncOnly`模式：仅sync，不执行命令
- `ForceSyncLarge`：强制同步大仓库
- `Checksum`：rsync校验checksum

## 5. 工程价值与二次开发点

### 5.1 可复用的CI/CD集成模板
- Local Hydration的workflow YAML解析器可复用于任何需要将本地workflow映射到远程执行的场景
- GitHub Runner Registration流程可作为self-hosted runner动态注册的参考实现

### 5.2 可复用的任务编排框架
- Job生命周期（warmup→hydrate→run→stop）与stop policy设计可直接复用于任何需要远程资源编排的CI工具
- `jobPlanCommands` 的dry-run模式是优秀的任务编排可视化实现

### 5.3 可扩展的hydration协议
- Actions Hydration State Marker（远程文件标记）是轻量级状态传递机制
- `crabbox-ready` + hydration marker 的双重验证模式可复用于任何远程就绪检测
