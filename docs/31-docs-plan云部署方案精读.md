---
title: docs/plan 云部署方案精读
summary: docs/plan/ 设计文档精读：cloud-workers 历史方案（superseded）、runners 统一部署模型（revision 2）、computer-use v2 架构、worker-hibernation、ui-channels、memory-provenance
status: 有效
type: 报告
updated: 2026-08-29
---

# docs/plan 云部署方案精读

## 概览

`docs/plan/` 是 OpenClaw 的设计规划文档目录，约 6 文件、约 1900 行 Markdown。它记录了从 cloud-workers 到 runners 的架构演进、computer-use v2 的实施计划、worker 休眠策略、UI channels 设计、memory-provenance 溯源方案。

### 文件清单

| 文件 | 行数 | 状态 | 核心内容 |
|------|------|------|----------|
| `cloud-workers.md` | 232 | Superseded | 云 worker 历史方案（SSH 反向隧道） |
| `runners.md` | 595 | Active | 统一 runner 模型（revision 2，进行中） |
| `computer-use.md` | 224 | Active | Computer Use v2 实施计划 |
| `worker-hibernation.md` | 342 | Active | Worker 休眠/唤醒策略 |
| `ui-channels.md` | 284 | Active | UI channels 设计 |
| `memory-provenance.md` | 234 | Active | Memory 溯源方案 |

## runners.md：统一部署模型

### 命名规范

```
Session   gateway-owned: transcript, identity, placement, managed worktree.
Node      a paired machine holding an outbound connection to the gateway.
Runner    anything that can own a session's turn loop or delegated execution.
Worker    the per-turn child process (openclaw worker) used only by worker-turn placement.
Isolation a property OF the runner (none | docker | podman), not a place.
```

**关键决策**：
- **Nodes host sessions**： Revision 1 的 "no turn loops on the node" 被推翻
- **`openclaw worker` 成为 node-supervised child**：一台机器既可以做 paired device 也可以做 cloud worker
- **SSH 不是设备传输**： Gateway 从不主动拨号设备；设备总是主动出站连接

### 里程碑

| # | Milestone | Status |
|---|-----------|--------|
| 0 | This plan (revision 2) | landed |
| 2 | `openclaw resume` + web Continue | in progress |
| 3 | `openclaw connect` one-paste onboarding | in progress |
| 4 | Picker: grouping, placement, liveness, enrichment | landed |
| 6 | Node worker provider (device runners) | in progress |
| 7 | Bundle push consent + runner updates | in progress |
| 8 | Stop-and-continue moves and offline recovery | landed |
| 9 | Node exec-server carrier | in progress |
| 10 | Cloud convergence | landed |

### 架构演进

**Revision 1 (2026-08-08)**： session/runner 词汇、naming rulings、milestone skeleton

**Revision 2 (2026-08-11)**：
- 第二轮深代码读取（worker admission、tunnel、sync、node channel、scope model）
- 行业调研（GitHub/GitLab/Buildkite/CircleCI runners、Tailscale、VS Code tunnels、Coder、Gitpod Flex、Amp、Cursor/Claude/Codex cloud）
- 静态拆解 Amp's runner transport
- 新鲜 adversarial review

## cloud-workers.md：历史方案（Superseded）

### 原始问题

Agent sessions 在 gateway 进程运行，计算受单机限制，长任务占用资源，并行工作竞争。

### 原始目标

- 在 ephemeral remote machine 上运行完整 agent session
- 无 standing credentials on worker
- 完全自动化 provision/sync/run/collect/destroy
- 支持 days-long sessions

### 被取代的决策

- **Loop on the worker, inference through the gateway**： chosen（选项 3）
- **SSH only transport**： 被 node-backed worker 取代
- **Dedicated loopback listener**： 已移除

## computer-use.md：v2 实施计划

### 问题

Computer use 最初是 foreground-only：
- macOS： Peekaboo + CGEvent primitives 驱动共享光标
- cua-computer plugin： 仅支持 CUA global desktop scope

### 目标

- One typed `computer.act` v2 contract
- Two first-class macOS providers： CUA + Peekaboo
- Windows/Linux 通过 bundled plugin
- Model guidance： background-first ladder

### 决策

1. **No backward compatibility**： v2 替换 v1，旧客户端收到 `COMPUTER_CONTRACT_MISMATCH` 错误
2. **Production LOC is a hard constraint**： net-new LOC ≤ +1500
3. **Peekaboo is ours to change**： 上游修复 gaps
4. **Bundle CUA on macOS**： 38 MB universal binary，app-spawned
5. **Both providers ship together**： Settings picker
6. **`invoke_menu` joins v2 action union**

### 状态（2026-08-25/26）

- **CUA live vertical PASSED**： headless node host 注册为 `prov=cua-computer`
- **macOS node-channel silent failure fixed**： node-host worker 启动失败不再永久杀死 node channel
- **Managed node-CLI schema drift repaired**： dev-main apps 迁移 state DBs

## worker-hibernation.md：Worker 休眠

### 核心概念

Worker hibernation 允许长时间 idle 的 worker 进入休眠状态以节省资源。

### 策略

- **Hibernate trigger**： idle 时间超过阈值
- **Wake trigger**： 新 session dispatch 或 manual resume
- **State preservation**： worker state 持久化到 SQLite
- **Bundle cache**： warm lease 跳过 reinstall

## ui-channels.md：UI Channels 设计

### 核心概念

UI channels 是 Control UI 与 Gateway 之间的通信层。

### 设计要点

- **Single source of truth**： Gateway 持有所有 channel 状态
- **Lazy loading**： channels 按需加载
- **Error isolation**： channel 错误不影响其他 channels

## memory-provenance.md：Memory 溯源

### 核心概念

Memory provenance 追踪记忆的起源和流转。

### 设计要点

- **Source tracking**： 每条记忆记录来源（user/model/system）
- **Chain of custody**： 记忆从创建到晋升的完整链路
- **Verification**： 可验证记忆的真实性

## 可二次开发性

**中高**。docs/plan/ 是设计文档，但反映了架构决策：

### 可借鉴的设计
1. **Runner 模型**： 统一 session/runner/node 词汇
2. **Cloud convergence**： Crabbox profile + node-backed worker
3. **Computer Use v2**： typed contract + capability-filtered
4. **Worker hibernation**： idle 时休眠节省资源

### 实施参考
- runners.md 的 milestone table 是实施路线图
- computer-use.md 的 tracker table 是 wave 执行跟踪
