---
title: Crabbox run系统深挖
summary: Crabbox runCommand核心执行流程：双模式路由、租约生命周期、sync同步、远程命令执行、失败重试、就绪池与协调器、结果收集与证明
type: 方案
status: 有效
updated: 2026-08-29
---

# Crabbox run系统深挖

`run` 是 Crabbox CLI 最复杂的顶级命令（4249 行），负责在远程租约上执行命令并收集结果。它采用**双模式路由**（DelegatedRun vs SSHLease）、**全生命周期租约管理**、**增量/全量双模同步**、**流式输出捕获**与**丰富的结果证明**。

---

## 1. runCommand入口与参数解析

`runCommand` → `runCommandWithBenchmarkRecord` 为统一入口，一次性注册 50+ 个 CLI flag（`registerRunFlags`），覆盖租约、同步、结果捕获、proof、attestation 等维度：

- **租约控制**：`--id`（复用现有租约）、`--keep`、`--keep-on-failure`、`--reclaim`
- **同步控制**：`--no-sync`、`--sync-only`、`--full-resync`、`--checksum`、`--fresh-pr`
- **执行控制**：`--shell`、`--script`、`--preflight`、`--label`、`--preset`、`--scenario`
- **结果控制**：`--junit`、`--results-auto`、`--fail-on-test-failures`、`--capture-stdout/stderr`、`--download`
- **制品控制**：`--artifact-glob`、`--require-artifact`、`--require-artifact-schema`
- **证明与认证**：`--emit-proof`、`--attest`、`--lease-output`
- **就绪池**：`--pool`、`--pool-compatibility-key`、`--pool-identity-file`、`--pool-return`

参数通过 `runFlagValues` 结构体集中管理，最终映射为 `RunRequest` 对象。

---

## 2. 双模式路由

`run` 根据后端 Provider 类型分两条路径：

### 2.1 DelegatedRun 路径

当 `backend.(DelegatedRunBackend)` 成功转型时：

- 直接调用 `delegated.Run(ctx, runReq)`，由 Provider 自己处理租约、同步、执行全流程
- 支持 `--script`（通过 `FeatureModuleRun` 能力）
- 不支持 `--require-artifact-schema`、`--preflight`、`profile doctor`、`--pool`
- 返回 `RunResult`，可直接生成 proof、attest receipt
- 典型代表：Blacksmith（Docker 容器化运行）、本地模块运行时

### 2.2 SSHLease 路径

当 Provider 为 `SSHLeaseBackend` 时，走完整本地执行管线（详见后续章节）。

---

## 3. 租约生命周期管理（SSHLease 路径）

### 3.1 租约获取

两种进入方式：

1. **复用现有租约**（`--id <leaseID>`）：`resolveSSHLeaseTarget` 解析，从 Coordinator 或 Provider 直接获取
2. **新建租约**（无 `--id`）：`sshBackend.Acquire(ctx, AcquireRequest{...})`，带重试机制

租约获取后记录 `acquired = true`，用于后续释放决策。

### 3.2 租约替换（SSH Before Command Failure）

关键机制：若 sync 完成后、执行命令前 SSH 不可达，自动触发**一次**租约替换：

```
retrySync:
    同步 → SSH 失败 → 释放旧租约 → 重新 Acquire → 重新 Sync → 执行
```

替换条件（`shouldReplaceLeaseAfterBeforeCommandSSHFailure`）：
- 错误码为 5（SSH 超时）
- 本次运行**新获取**的租约（非复用）
- 使用 Coordinator（有更大概率能快速替换）
- 未指定 `--no-sync`、`--sync-only`、`--slug`

替换过程中重置所有状态（workdir、hydration、timing），确保干净重试。

### 3.3 租约释放

通过 `defer` 链控制释放时机，支持 `--stop-after` 策略：

| stopAfter | 释放时机 |
|-----------|---------|
| never | 从不释放 |
| always | 无论成功失败都释放 |
| success | 仅成功时释放 |
| failure | 仅失败时释放 |
| auto（默认） | 新获取且未 `--keep` 时释放 |

释放前先执行 `QuiesceForLeaseRelease`（确保 workspace owner 无残留子进程），然后调用 `releaseBackendLeaseBestEffort`：
1. 可选：刷新租约目标（`RefreshReleaseLeaseTarget`）
2. 清理连接（本地 + 远程：actions hydration stop、egress daemon、tailscale logout）
3. 调用 `backend.ReleaseLease(ctx, ReleaseLeaseRequest{Force: true, ...})`
4. 注册 Coordinator 释放

Coordinator 释放采用**带退避的重试**（最多 5 次，间隔 2/4/6/8/10 秒），并支持异步观察释放完成状态。

---

## 4. 同步系统（Sync）

### 4.1 同步模式选择

`run` 支持三种同步模式，按优先级尝试：

1. **Git Overlay**（最高效）：仅同步变更文件，通过远程 git 操作实现增量应用
2. **Manifest Sync**（回退）：基于 rsync + NUL 分隔的 file list 同步
3. **Fresh PR Checkout**：直接远程 checkout PR，支持 `--apply-local-patch`

### 4.2 Git Overlay 流程

- 本地构建 `syncManifest`（git ls-files + includes/excludes 规则）
- 生成 overlay snapshot 检测本地变更
- 远程执行 `git overlay` 脚本：初始化基础仓库 → 仅 apply 变更文件
- 若远程 git overlay 准备失败（边界违规等），自动回退到 manifest sync
- 本地 checkout 变更时也会触发 fallback

### 4.3 同步指纹（Fingerprint）

- 本地计算文件集合的指纹（git tree hash 或内容 hash）
- 远程读取对应指纹
- 若一致则 **跳过同步**（`syncSkipped = true`）
- full-resync 或 git-overlay 模式下禁用指纹

### 4.4 同步细节

- **rsync**：通过 `rsyncOptions` 控制 checksum/delete/timeout/heartbeat
- **Windows 原生**：走 `syncWindowsNative`（archive 模式，非 git overlay）
- **finalize 阶段**：写入 manifests、prune 删除、git hydrate、fingerprint 原子替换
- **幂等性**：关键步骤（mkdir、manifest write、prune）使用 `runIdempotentSSHCombinedOutput`

---

## 5. 远程命令执行

### 5.1 命令构建

根据目标平台和选项构建远程命令：

- **POSIX SSH**：`remoteCommandWithEnvFiles` / `remoteShellCommandWithEnvFiles`
- **Windows Native**：`windowsRemoteCommandWithEnvFiles`
- **Script 模式**：上传脚本到 `.crabbox/scripts/` 后执行

### 5.2 流式输出管道

stdout/stderr 通过 `io.MultiWriter` 并行写入多个消费者：

```
stdout → a.Stdout（终端输出）
       → &logBuffer（保留日志，用于 failure tail / receipt）
       → stdoutEvents（流式事件记录）
       → stdoutTail（尾部缓冲区，failure 时打印）
       → stdoutPhaseWriter（阶段标记，用于 phase tracking）
       → attestDigest（SHA256 累加，用于 attestation）
       → streamCaptures.stdout（文件捕获）
```

stderr 同理。

### 5.3 阶段跟踪

`phaseTracker` 记录命令执行各阶段耗时，最终输出 `command_phases` 时间线。

---

## 6. 失败处理与证据收集

### 6.1 失败分类

`classifyRunOutcomeFailure` 根据退出码和日志内容分类：
- `BlockedStage`：阻塞阶段（如 sync、bootstrap、command）
- `ResourceExhaustion`：资源耗尽（OOM、disk full）
- `RetryLikely`：是否建议重试

### 6.2 失败证据

`beginRunFailureEvidence` 在命令执行期间启动异步收集：
- 远程截屏（如果支持）
- 系统日志
- 进程列表
- 网络状态

`collectRunFailureEvidence` 在失败后同步收集并打包。

### 6.3 Failure Bundle

失败时自动打包：
- 捕获的 stdout/stderr 文件
- 远程系统信息
- 运行元数据（lease ID、run ID、command、timing）

---

## 7. 就绪池（Ready Pool）

就绪池允许**借用预热的租约**，跳过租约获取和大部分同步：

### 7.1 借用流程

```
coord.BorrowReadyPoolLease(poolKey, input) 
    → 获得 borrowedPool.Entry（含 leaseID、workdir、commit、identity）
    → 设置 *leaseIDFlag = res.Entry.LeaseID
    → 启动心跳（30s 间隔）
    → 直接使用借用租约的 workdir
```

### 7.2 运行与清理

- 运行完成后，先执行 `lifecycleOwner.QuiesceForLeaseRelease`
- 根据 `--pool-return` 策略决定是否 scrub：
  - `auto`/`ready`：保留工作目录
  - `drain`/`release`：清理并验证 hydration 状态
- 最后调用 `coord.ReturnReadyPoolLease` 归还租约

---

## 8. 协调器集成（Coordinator）

### 8.1 心跳机制

`startCoordinatorHeartbeat` 通过 Coordinator 的 control 连接或 REST API 定期上报：
- 心跳间隔：`idleTimeout / 3`（最小 5s，最大 60s）
- 可选更新 idle timeout
- 附带遥测数据（CPU、内存、磁盘）

### 8.2 租约观察

`startCoordinatorLeaseWatch` 每 10 秒检查租约状态，若租约被其他进程释放，立即取消本地上下文。

### 8.3 释放观察

`observeCoordinatorReleaseCompletion` 轮询 Coordinator 直到租约进入 `released` 终态，最长等待 5 分钟。

---

## 9. 结果收集与报告

### 9.1 Timing Report

完整的 timing 报告包括：
- 端到端时长（end-to-end）
- 租约获取时长
- bootstrap 等待时长
- 同步时长（含各步骤明细：manifest、rsync、git overlay、finalize）
- 命令执行时长（含 phase 明细）
- 失败分类信息

支持 `--timing-json` 输出和 `--timing-record` 追加到 JSONL 存储。

### 9.2 JUnit 结果

`collectRemoteJUnitResults` 远程收集 JUnit XML 文件，支持：
- `--junit` 指定路径
- `--results-auto` 自动扫描常见路径
- `--fail-on-test-failures` 将测试失败映射为非零退出码

### 9.3 Artifacts

- **文件收集**：`--artifact-glob` 匹配远程文件打包
- **必需制品**：`--require-artifact` 确保命令成功后文件存在
- **Schema 验证**：`--require-artifact-schema` 校验 JSON 结构
- **下载**：`--download remote=local` 单独下载文件
- **Proof**：`--emit-proof` 生成证明块（含命令、日志摘录、变量）
- **Attest**：`--attest` 生成 ed25519 签名的 receipt

### 9.4 失败摘要

`printRunFailureDigest` 在失败时输出结构化摘要，包含：
- Provider、lease ID、run ID
- 目标 OS、Windows mode
- 命令显示
- 失败分类
- 重试建议
- Stop command

---

## 10. 其他关键机制

### 10.1 Env Forwarding

- 通过 `--allow-env`、`--env-from-profile` 控制允许传递的环境变量
- `env-helper` 模式：上传环境变量文件到远程，生成可复用的 helper 脚本
- 自动过滤敏感变量（如桌面密码）

### 10.2 Fresh PR

`--fresh-pr owner/repo#123` 直接远程 checkout PR：
- 生成独立的 workdir 名称
- 支持 `--apply-local-patch` 在 PR 基础上应用本地 diff
- 禁用同步指纹和 git overlay

### 10.3 Actions Hydration

- **本地 hydration**：本地运行 GitHub Actions job，将产物同步到远程
- **自动 hydration**：当检测到 JS 运行时命令（npm/pnpm/yarn/node）时自动触发
- **hydration 标记**：远程 `.crabbox/actions/` 目录记录 hydration 状态
- **stop marker**：租约释放时写入 stop marker，通知 Actions runner 终止

### 10.4 Profile & Preset

- `--preset`：展开预配置的命令模板
- `--scenario`：预设变量简写
- `profile doctor`：在远程验证镜像是否满足 profile 要求（仅 SSHLease 支持）

---

## 11. 架构总结

```
runCommand
├── 参数解析 & 验证
├── 配置加载（多层级：文件→环境→命令行）
├── 模式路由
│   ├── DelegatedRun → delegated.Run(req)
│   └── SSHLease
│       ├── 租约获取/复用/就绪池借用
│       ├── 网络解析（Tailscale/公网 fallback）
│       ├── 租约替换机制（SSH before command failure）
│       ├── Sync 同步
│       │   ├── Git Overlay（增量）
│       │   ├── Manifest Sync（全量）
│       │   ├── Fresh PR Checkout
│       │   ├── 指纹跳过
│       │   └── Windows Native Archive
│       ├── Actions Hydration
│       ├── 远程命令执行
│       │   ├── 流式输出（MultiWriter）
│       │   ├── Phase Tracking
│       │   ├── Failure Evidence
│       │   └── Stream Capture
│       ├── 结果收集
│       │   ├── JUnit 解析
│       │   ├── Artifact 收集
│       │   ├── Schema 验证
│       │   └── 文件下载
│       ├── Proof & Attestation
│       └── 租约释放
└── 报告输出
```

---

## 12. 工程亮点

1. **全生命周期租约管理**：从获取、使用、替换到释放的完整状态机
2. **自适应同步策略**：根据远程状态自动选择最优同步方式
3. **丰富的失败恢复**：租约替换、hydration 重试、SSH 重试
4. **可观测性**：细粒度 timing、phase tracking、stream events、failure evidence
5. **可验证性**：Proof、Attestation、SHA256 log digest
6. **资源安全**：env 过滤、secret 风险标记、connection cleanup
