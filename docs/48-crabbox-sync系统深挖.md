---
title: Crabbox sync系统深挖
summary: 深挖Crabbox的workspace同步系统，包括archive sync与git overlay双模式、SyncManifest构建、guardrail限流、Windows远程同步及幂等性保障机制
type: 方案
status: 有效
updated: 2026-08-29
---

# Crabbox sync系统深挖

## 1. 核心定位

Crabbox的sync系统负责将本地workspace文件同步到远程provider环境。设计目标：
- **跨平台一致性**：Linux/Windows/Docker容器统一抽象
- **增量优先**：Git Overlay仅传输变更，减少带宽
- **安全边界**：hermetic bash/PowerShell脚本，禁用交互式git，防止远程命令注入
- **可观测性**：manifest、fingerprint、timing phase全链路可审计

## 2. 双模式架构

### 2.1 Archive Sync（默认兜底）
**文件**：`internal/cli/delegated_archive_sync.go`、`sync_archive.go`

**流程**：
1. `PrepareDelegatedArchive`：本地构建workspace tar.gz快照
2. `RunDelegatedArchiveSync`：上传远程 → 解压 → 原子替换

**关键细节**：
- 使用 `gzip + tar` 流式打包，128KB buffer拷贝
- `manifest` 先于archive计算（本地规划不计入transfer timeout）
- `stagingDir` 模式支持原子替换：先解压到 `.workdir.crabbox-sync-<suffix>`，再 `mv` 覆盖
- 超时控制：archive阶段和transfer阶段分别计时，prepared archive会扣除已用时间

### 2.2 Git Overlay（增量优化）
**文件**：`internal/cli/sync_git_overlay.go`

**触发条件**（`decideGitOverlay`）：
- Linux目标（非Windows/WSL2）
- `cfg.Sync.GitSeed = true` + `cfg.Sync.Delete = true`
- 无include白名单
- 远程URL不含凭据，且支持http/https/file协议
- 本地git状态干净（无sparse checkout、无未合并index、无submodule）
- `validateGitOverlayManifest` 通过（HEAD未变、index未变、tree未变）

**远程脚本结构**（`remotePrepareGitOverlay`）：
```bash
# 1. Hermetic环境：清空HOME/XDG/GIT_CONFIG，禁用交互式提示
# 2. 安全校验：overlay_workspace_safe / overlay_metadata_safe / overlay_runtime_state_safe
# 3. Git fetch：blob:none partial clone，验证advertised branch/target/tree
# 4. Checkout：git checkout --detach + git reset --hard
# 5. Git clean：保留.crabbox/，智能清理node_modules/.yarn cache等
# 6. 写入manifest到.git/crabbox/sync-manifest
```

**Fallback机制**：
- 远程脚本exit code 78表示fallback到archive sync
- 输出 `CRABBOX_GIT_OVERLAY_FALLBACK:<reason>` 到stderr
- 本地原因枚举：`unsupported_target`、`full_resync`、`credential_origin`、`filtered_history_unsupported` 等

**安全模型**：
- `gitOverlayHermeticFunctions` 重写git函数，注入 `GIT_CONFIG_NOSYSTEM=1`、`protocol.allow=never`（仅http/https/file）、`fetch.recurseSubmodules=false`
- `overlay_workspace_safe` 校验：无symlink .git、无.git/info/alternates、无.git/info/attributes、config无include/url.insteadof/protocol/credential/filter/extensions/worktreeconfig
- `overlay_metadata_safe` 校验：.git/crabbox 无symlink，仅允许 `sync-manifest*|sync-deleted*|sync-fingerprint*|sync-finalize*|sync-git-status*|git-hydrate-base*`
- `overlay_runtime_state_safe` 校验：.crabbox 无symlink，子目录 env/scripts/logs/captures/runs 均为目录

## 3. SyncManifest构建

**文件**：`internal/cli/repo.go`（`syncManifestFilteredRules`）

### 3.1 数据源
```go
type SyncManifest struct {
    Files                    []string  // 待同步文件清单（git ls-files --cached --others --exclude-standard）
    Deleted                  []string  // 本地已删除但远程存在的 tracked 文件
    Changed                  []string  // 工作区已修改文件（git diff --name-only + --cached + ls-files --others）
    OverlayFiles             []string  // Changed中属于Files子集的部分（增量overlay内容）
    ProtectedTrackedExcludes []SyncProtectedTrackedExclude  // 被built-in exclude保护但仍在manifest中的tracked文件
    Bytes                    int64
    ChangedBytes             int64
    OverlayBytes             int64
}
```

### 3.2 排除规则优先级
1. `protectedSyncExcludes`（最高）：`.crabbox/env`、`.crabbox/scripts`、`.crabbox/logs`、`.crabbox/captures`、`.crabbox/runs`
2. 配置的 `sync.exclude` 规则
3. `.crabboxignore` 文件
4. Git标准排除（`.gitignore`、`.git/info/exclude`）

### 3.3 保护机制
当tracked文件命中了protected exclude规则时，不会从Files中剔除，但会记录到 `ProtectedTrackedExcludes`，并在preflight时告警，提醒用户这些文件会被强制同步。

## 4. Guardrail限流系统

**文件**：`internal/cli/repo.go`（`evaluateSyncGuardrail`）

### 4.1 阈值配置（`SyncConfig`）
```go
type SyncConfig struct {
    WarnFiles   int      // 文件数警告阈值
    WarnBytes   int64    // 字节数警告阈值
    FailFiles   int      // 文件数失败阈值
    FailBytes   int64    // 字节数失败阈值
    AllowLarge  bool     // 是否禁用限流（--force-sync-large / CRABBOX_SYNC_ALLOW_LARGE=1）
}
```

### 4.2 评估逻辑
- 优先评估 `Changed`（dirty delta），若存在则限流基于变更量；否则基于全量candidate
- **Fail**：立即终止，提示使用 `--force-sync-large`
- **Warn**：输出top dirs分布，建议加入 `.crabboxignore`

## 5. Windows远程同步

**文件**：`internal/cli/sync_windows_target.go`

### 5.1 流程差异
Windows不走Git Overlay（仅archive sync）：
1. `windowsPrepareWorkdir`：PowerShell清理workdir（保留`.git`）
2. `windowsGitSeed`：若coherence启用，远程clone git仓库（`--filter=blob:none --no-checkout`）
3. `CreateSyncArchive`：本地打包tgz
4. `windowsExtractArchive`：PowerShell调用 `tar -xzf - -C $workdir`
5. `windowsGitCoherence`：远程Git index原子替换（compare-and-swap）

### 5.2 长路径处理
```go
// windowsGitRootIdentityScript 使用 GetFinalPathNameByHandle 解析8.3短路径别名
// 确保比较时 canonical path 一致
```

### 5.3 Git Coherence（Windows专属）
- 通过 `GIT_INDEX_FILE` 环境变量创建候选index
- 使用 `IO.File::Replace` 实现原子替换（需lock文件标记owner）
- 并发检测：替换前后index字节对比，不一致则回滚
- HEAD原子更新：`git update-ref --no-deref HEAD $target $oldHead`，失败回滚

## 6. Checkpoint Archive（cp_archive.go）

**文件**：`internal/cli/cp_archive.go`

### 6.1 与Sync Archive的区别
- **Sync Archive**：workspace文件同步（基于git manifest）
- **Copy Archive**：通用目录/文件复制（用于checkpoint restore、跨provider迁移）

### 6.2 核心机制
- `createCopyArchive`：本地tar.gz打包，支持symlink follow（`-L`）
- `uploadResolvedSSHArchive` / `downloadResolvedSSHArchive`：SSH传输
- `extractValidatedCopyArchive`：远程解压，payload根目录校验
- `publishCopyArchivePayload`：原子mv到最终目标

### 6.3 安全限制
```go
var defaultCopyArchiveLimits = copyArchiveLimits{
    maxEntries:         1_000_000,
    maxFileBytes:       64 << 30,    // 64GB单文件
    maxTotalBytes:      256 << 30,   // 256GB总大小
    maxCompressedBytes: 256 << 30,   // 256GB压缩后
}
```

### 6.4 远程事务保证
远程bash脚本实现事务语义：
- 创建 `.crabbox-cp-owner.<pid>` 标记owner身份（PID + 进程启动时间）
- `ln` 原子链接创建transaction marker
- mv前先mv到backup，失败则 `recover_transaction` 回滚
- 使用 `sync` 确保fsync落地

## 7. 配置模型

### 7.1 SyncConfig字段
| 字段 | 类型 | 说明 |
|------|------|------|
| Excludes | []string | 同步排除模式 |
| Includes | []string | 同步包含白名单（空=全量） |
| Delete | bool | 是否删除远程多余文件 |
| Checksum | bool | 是否校验checksum |
| GitSeed | bool | 是否启用git seed/clone |
| GitOverlay | bool | 是否启用git overlay增量同步 |
| Fingerprint | bool | 是否生成sync fingerprint |
| BaseRef | string | git base ref（用于coherence） |
| Timeout | time.Duration | 同步超时 |
| WarnFiles/WarnBytes | int/int64 | 警告阈值 |
| FailFiles/FailBytes | int/int64 | 失败阈值 |
| AllowLarge | bool | 禁用限流 |

### 7.2 环境变量
- `CRABBOX_SYNC_ALLOW_LARGE=1`：等价于 `AllowLarge=true`

## 8. 关键安全设计

1. **Hermetic远程执行**：所有远程bash脚本均通过 `/usr/bin/env -i` 清空环境，仅保留最小PATH
2. **路径安全**：`safeRepoRel` 禁止 `..`、绝对路径、空路径；远程删除前校验symlink ancestor
3. **凭据隔离**：远程URL含凭据时自动禁用git seed/overlay，防止泄露
4. **幂等性**：stagingDir + 原子mv + backup/rollback，确保中途失败可恢复
5. **并发控制**：checkpoint使用 `flock`，copy archive使用 `lock` 文件 + PID owner验证

## 9. 工程价值与二次开发点

### 9.1 可复用的sync框架
- `SyncManifest` + `SyncExcludeRules` 可作为独立库提取，用于任何git-based workspace同步场景
- `evaluateSyncGuardrail` 提供了通用的文件传输限流模型

### 9.2 可扩展的provider对接
- 新增provider只需实现 `Upload(ctx, remotePath, reader)` 和 `Exec(ctx, command)` 回调
- `RunDelegatedArchiveSync` 已抽象为provider无关的编排器

### 9.3 Windows适配模板
- `sync_windows_target.go` 中的PowerShell hermetic脚本模式（清空环境、禁用交互、校验路径）可直接复用于其他需要安全远程执行的场景
