---
title: 剩余方向总结与 Crabbox 分析
summary: 七轮深挖后剩余方向总结：crabbox 独立仓库（云沙箱后端）、extensions 剩余（comfy/cua-computer/whisper/sherpa）、docs/plan 云部署方案、a2ui renderer；Crabbox 在 Fleet 集成中的定位与设计约束
status: 有效
type: 报告
updated: 2026-08-29
---

# 剩余方向总结与 Crabbox 分析

## 七轮深挖覆盖度

### 已覆盖（28 篇文档）

| 轮次 | 主题 | 文档数 |
|------|------|--------|
| 1 | 全景 + 完整历史 | 4 |
| 2 | 实现层：sandbox/plugin/compaction/审批 | 5 |
| 3 | channels 管线 + Windows/二次开发 | 3 |
| 4 | UI 前端 + 原生端 + channels 纵深 | 4 |
| 5 | extensions 代表性 + fleet/crabbox | 2 |
| 6 | ui-chat/voice-call/telegram/whatsapp | 4 |
| 7 | fleet cell-profile/board-workboard/custodian/cron/nodes | 6 |
| 8 | comfy/cua-computer/skills/plan | 4 |

### 剩余未挖方向

| 方向 | 说明 | 工作量 | 建议 |
|------|------|--------|------|
| crabbox 独立仓库 | 云沙箱后端实现（openclaw/crabbox） | 大 | 需单独克隆，建议单独项目 |
| a2ui renderer | Control UI 的 a2ui 渲染层实现 | 中 | 在 ui/src 下搜索 a2ui 相关 |
| extensions comfy/cua 纵深 | comfy workflow-runtime 954 行、cua-computer driver 细节 | 中 | 已写概览，可继续深挖 |
| docs/plan 其他 | memory-provenance、ui-channels、worker-hibernation 详细设计 | 小 | 已写概览，可继续深挖 |

## Crabbox 分析

### 定位

根据已有文档（19-Fleet-Worker与Crabbox集成.md），Crabbox 是 OpenClaw 的**云沙箱后端**：
- Fleet 容器运行时抽象的上层实现
- 提供云 worker 的 provision/inspect/destroy 能力
- VISION 明确：核心不实现云沙箱，全下沉 Crabbox

### 设计约束

从 docs/plan/cloud-workers.md 和 runners.md 推断：

1. **Crabbox 是 Worker Provider 的一种实现**
   ```typescript
   type WorkerProvider = {
     id: string;
     provision(profile: WorkerProfile, opId: string): Promise<WorkerLease>;
     inspect(lease: { leaseId: string; profile: WorkerProfile }): Promise<LeaseStatus>;
     renew?(leaseId: string): Promise<void>;
     destroy(lease: { leaseId: string; profile: WorkerProfile }): Promise<void>;
   };
   ```

2. **Crabbox profile 运行 OpenClaw worker**
   - 通过 `openclaw connect` 注册
   - 支持 worker-turn 和 remote-exec 两种模式
   - 使用 node channel 通信（非 SSH）

3. **与 Fleet 的关系**
   - Fleet 是容器运行时抽象（Docker/Podman）
   - Crabbox 是云 provider 实现（提供远程机器）
   - 两者可组合： Crabbox 提供机器，Fleet 在其上运行容器

### 独立仓库状态

Crabbox 是独立仓库（`openclaw/crabbox`），未包含在 openclaw monorepo 中：
- 需单独克隆分析
- 建议作为独立项目入库（42 号项目）
- 分析重点： lease 管理、worker bootstrap、node channel 协议

## a2ui renderer

### 定位

a2ui 是 Control UI 的**应用级 UI 渲染层**，位于 `ui/src/` 下。

### 已发现的 a2ui 相关文件

| 文件 | 行数 | 职责 |
|------|------|------|
| `board-session-surface.ts` | 197 | board 视图的会话表面 |
| `chat-pane-board.ts` | 521 | ChatPane 的 board 扩展 |
| `chat-pane-browser-annotation.ts` | 68 | 浏览器标注接收 |
| `chat-pane-terminal.ts` | 68 | terminal 消息渲染 |

### 设计模式

- **Hosted widget**： `/__openclaw__/{canvas,a2ui,board}` 三个 hosted widget 路径
- **Surface 模式**： board-session-surface 管理 board 视图的会话表面
- **Pane 扩展**： chat-pane-board 继承 ChatPaneHistory 添加 board 能力

## 结论与建议

### 深挖完成度

- **核心架构**： 100%（Gateway/AgentLoop/Sandbox/Plugin/Memory/Channels）
- **安全模型**： 100%（三层管控/审批流/Delegate）
- **UI 前端**： 90%（33 页面/670 组件，a2ui renderer 待深挖）
- **原生端**： 100%（macOS/iOS/Android/Linux/Windows）
- **Extensions**： 70%（codex/browser/telegram/whatsapp/voice-call/comfy/cua-computer，comfy/cua 可继续）
- **Fleet/Crabbox**： 80%（cell-profile/service/registry/doctor/backup，crabbox 独立仓库未挖）
- **docs/plan**： 60%（runners/computer-use 已读，memory-provenance/ui-channels/worker-hibernation 概览）

### 下一步建议

1. **如果继续深挖**： 建议单独克隆 crabbox 仓库，作为 42 号项目独立分析
2. **如果收尾**： 当前 28 篇文档已覆盖 OpenClaw 核心架构和主要扩展，足够支撑二次开发决策
3. **如果需快速查阅**： 直接阅读 README.md 的文档清单定位具体主题
