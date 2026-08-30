---
title: board 与 workboard 组件精读
summary: Control UI board/workboard 功能精读：board-session-surface、chat-pane-board、workboard 看板、browser-annotation 集成、custodian 管理页面
status: 有效
type: 报告
updated: 2026-08-29
---

# board 与 workboard 组件精读

## 概览

OpenClaw Control UI 的 board/workboard 是独特的可视化层，将聊天会话、浏览器标注、工作卡片和 dashboard 融合为统一的交互界面。核心文件分布在 `ui/src/pages/chat/`（board session surface、chat-pane-board、browser annotation）和 `ui/src/pages/workboard/`（workboard 看板页面）。

## board-session-surface

### 核心职责

`board-session-surface.ts`（197 行）管理 board 视图的会话表面渲染。

### 视图模式

```typescript
type BoardViewMode = "chat" | "split" | "dashboard";
```

三种模式：
- **chat**：纯聊天界面
- **split**：聊天 + board 分屏
- **dashboard**：纯 dashboard

### Dock 位置

```typescript
type BoardVisibleChatDock = "left" | "bottom" | "right" | "hidden";
```

Chat 面板可以停靠在左、底、右或隐藏。

### 懒加载 Board 组件

```typescript
export async function ensureBoardViewElement(): Promise<boolean> {
  if (customElements.get("openclaw-board-view")) {
    return false;  // 已注册，跳过
  }
  boardViewLoad ??= isMockBoardEnabled()
    ? import("../../components/board-view-placeholder.ts")
    : import("../../components/board/board-view.ts");
  await boardViewLoad;
  return true;
}
```

**设计要点**：
- 支持 mock board（开发/测试环境）
- 懒加载减少首屏 bundle 大小

## chat-pane-board

### 核心职责

`chat-pane-board.ts`（521 行）是 ChatPane 的 board 扩展，继承 `ChatPaneHistory`。

### 关键逻辑：sidebar layout 与 board 同步

```typescript
protected commitSidebarLayout(layout: SidebarLayout): void {
  const board = this.resolveBoardView();
  if (board.hasBoard && board.face === "dashboard" && board.provider.canMutate) {
    if (layout.open === true && board.dock === "hidden") {
      this.handleBoardDockChange(board.reopenDock);
    } else if (layout.open !== true && (board.dock === "left" || board.dock === "right")) {
      this.handleBoardDockChange("hidden");
    }
  }
  // ...
}
```

**设计要点**：
- 用户侧边栏面板开关与 board dock 状态联动
- Dashboard 模式下打开侧边栏自动 reopen dock
- 侧边栏关闭时自动隐藏 dock

## browser-annotation

### 核心职责

`chat-pane-browser-annotation.ts`（68 行）处理浏览器标注的接收与 admission。

### 接收流程

```typescript
export function receiveBrowserAnnotation(
  state: ChatPageHost | null | undefined,
  active: boolean,
  event: Event,
): boolean {
  // 1. 基础校验
  if (!state || !active || event.defaultPrevented || !(event instanceof CustomEvent)) {
    return false;
  }
  
  // 2. 提取标注数据
  const detail = event.detail as BrowserAnnotationDraft | null;
  if (!detail || typeof detail.modelContext !== "string" || typeof detail.dataUrl !== "string" || !detail.card) {
    return false;
  }
  
  // 3. Admission 检查
  if (!canAdmitBrowserAnnotation(state.chatAttachments, detail.modelContext)) {
    (event as BrowserAnnotationEvent).rejection = "limit";
    return false;
  }
  
  // 4. 创建 attachment
  const attachment = chatAttachmentFromDataUrl(detail.dataUrl, detail.fileName || "annotation", state.hello?.policy?.attachments);
  if (!attachment) return false;
  
  // 5. 添加到 state
  state.chatAttachments = [...state.chatAttachments, { ...attachment, browserAnnotation: { ... } }];
  state.requestUpdate?.();
  return true;
}
```

**设计要点**：
- 标注作为 chat attachment 存在，与普通图片/文件统一处理
- `canAdmitBrowserAnnotation()` 限制并发标注数量
- 被拒绝的标注保留在 browser panel 中，可后续重试

## terminal-message-identity

### 核心职责

`terminal-message-identity.ts`（127 行）管理 terminal 消息的 run identity 关联。

### Live Terminal Identity

```typescript
type LiveTerminalIdentity = {
  runId: string;
  afterBoundaryRunId?: string;
  disposition?: "aborted" | "error" | "timeout";
};
```

通过 WeakMap 关联 message 对象与 run identity，不修改 transcript 字节。

### Authoritative Terminal

```typescript
type AuthoritativeTerminal = {
  historyApplied: boolean;
  messageId: string;
  runId: string;
  sessionKey: string;
};
```

**设计要点**：
- WeakMap 确保垃圾回收时不阻塞
- `readSessionMessageIdentity()` 提取 message 中的身份信息
- `afterBoundaryRunId` 用于 causal boundary 跟踪

## workboard 看板

### 文件结构

| 文件 | 行数 | 职责 |
|------|------|------|
| `workboard-page.ts` | ~200 | 看板页面容器 |
| `view.ts` | ~300 | 看板视图 |
| `view-card.ts` | ~200 | 卡片组件 |
| `view-card-details.ts` | ~150 | 卡片详情面板 |
| `view-card-actions.ts` | ~100 | 卡片操作栏 |
| `workboard-card-dashboard.ts` | ~200 | 卡片 dashboard 嵌入 |
| `board-filter.ts` | ~100 | 看板过滤 |
| `agent-filter.ts` | ~80 | Agent 过滤 |

### 关键类型

```typescript
export type DeviceInventoryEntry = {
  id: string;
  name: string;
  displayName?: string;
  clientId?: string;
  clientMode?: string;
  platform?: string;
  version?: string;
  modelIdentifier?: string;
  remoteIp?: string;
  roles: string[];
  scopes: string[];
  connected: boolean;
  autoApproved: boolean;
  lastSeenAtMs?: number;
  approvedAtMs?: number;
  presence?: PresenceEntry;
  device?: PairedDevice;
  node?: NodeListEntry;
};
```

## custodian 管理页面

### 核心职责

`custodian-page.ts`（296 行）是 OpenClaw 的"管家"页面，提供 onboarding、channel 状态、系统变更历史等功能。

### 关键设计

```typescript
const SYSTEM_CHANGE_PAGE_SIZE = 50;
```

系统变更历史每页 50 条，通过 `openclaw.changes.list` API 分页加载。

### Channel Onboarding

```typescript
private ensureOnboardingChannelStatus(): void {
  const channels = this.channelsSource;
  if (!this.onboarding || this.store.channelOnboardingNudgeClosed || !channels) {
    return;
  }
  const channelState = channels.state;
  if (!channelState.connected || channelState.channelsSnapshot || channelState.channelsLoading || channelState.channelsError) {
    return;
  }
  void channels.refresh(false);
}
```

**设计要点**：
- Onboarding 模式自动检测 channel 状态
- 当 channels 就绪但未配置 active channel 时，显示 onboarding nudge
- 通过 `custodian-surface` 组件渲染具体内容

## cron 自动化页面

### 核心职责

`view.ts`（1955 行）是 OpenClaw 的自动化（cron）页面，支持创建/编辑/管理定时任务。

### 表单状态

```typescript
type CronFormState = {
  name: string;
  scheduleAt?: string;
  everyAmount?: string;
  cronExpr?: string;
  staggerAmount?: string;
  triggerScript?: string;
  payloadText: string;
  payloadKind: "assistantTask" | "systemEvent";
  payloadModel?: string;
  payloadThinking?: string;
  timeoutSeconds?: number;
  deliveryMode: "channel" | "webhook";
  deliveryTo: string;
  // ...
};
```

### 表单验证

```typescript
const CRON_FIELD_LABEL_KEYS: Record<CronFieldKey, string> = {
  name: "cron.form.fieldName",
  scheduleAt: "cron.form.runAt",
  everyAmount: "cron.form.every",
  cronExpr: "cron.form.expression",
  staggerAmount: "cron.form.staggerWindow",
  triggerScript: "cron.form.triggerScript",
  payloadText: "cron.form.assistantTaskPrompt",
  payloadModel: "cron.form.model",
  payloadThinking: "cron.form.thinking",
  timeoutSeconds: "cron.form.timeoutSeconds",
  deliveryTo: "cron.form.to",
  failureAlertAfter: "cron.form.failureAlertAfter",
  failureAlertCooldownSeconds: "cron.form.failureAlertCooldown",
};
```

### 调度类型

```typescript
const SCHEDULE_KIND_FILTER_LABELS: Record<CronJobsScheduleKindFilter, string> = {
  all: "cron.jobs.all",
  at: "cron.form.at",
  every: "cron.form.every",
  cron: "cron.form.cronOption",
  "on-exit": "cron.form.repeatOnExit",
  stream: "cron.form.repeatStream",
};
```

**设计要点**：
- 支持多种调度类型：at、every、cron expression、on-exit、stream
- 支持 channel delivery 和 webhook delivery 两种投递模式
- 内置建议（suggestions）帮助用户快速创建任务

## nodes 设备管理

### 核心职责

`ui/src/lib/nodes/inventory.ts`（417 行）构建统一的设备/节点清单，用于 Devices 页面展示。

### 合并策略

```typescript
export function buildDeviceInventory(params: {
  paired: PairedDevice[];
  nodes: Array<Record<string, unknown>>;
  presence?: PresenceEntry[];
}): DeviceInventoryGroup[] {
  // 1. 解析 node list entries
  const nodesById = new Map<string, NodeListEntry>();
  for (const raw of params.nodes) {
    const node = parseNodeListEntry(raw);
    if (node) nodesById.set(node.nodeId, node);
  }
  
  // 2. 解析 presence entries
  const presenceById = new Map<string, PresenceEntry>();
  for (const presence of params.presence ?? []) {
    for (const rawId of [presence.deviceId, presence.instanceId]) {
      const id = normalizeOptionalString(rawId)?.toLowerCase();
      if (id) presenceById.set(id, presence);
    }
  }
  
  // 3. 合并 devices 和 nodes
  // ...
}
```

### 设备分组

```typescript
function groupKey(entry: DeviceInventoryEntry): string {
  const name = entry.displayName?.trim().toLowerCase();
  if (name) return `name:${name}`;
  const clientId = entry.clientId?.trim().toLowerCase();
  const clientMode = entry.clientMode?.trim().toLowerCase();
  if (clientId || clientMode) return `client:${clientId ?? ""}:${clientMode ?? ""}`;
  return `id:${entry.id}`;
}
```

**设计要点**：
- 按 display name 或 client id 分组，同一台机器多个配对记录合并显示
- `listStaleInventoryEntries()` 识别可安全清理的陈旧条目
- 支持 presence beacons（无配对但有实时连接的客户端）

## 可二次开发性

**高**。Control UI 采用 Lit 组件化架构，模块边界清晰：

### 扩展点
1. **新增页面**：在 `ui/src/pages/` 下创建新目录，注册路由
2. **Board widget**：实现自定义 board view 组件
3. **Browser annotation**：扩展 annotation 类型和 admission 逻辑
4. **Cron 触发器**：新增 `schedule kind` 类型
5. **Device inventory**：自定义设备分组和过滤逻辑

### 限制
- 强依赖 Lit 框架，组件生命周期遵循其约定
- Gateway 能力声明（`GATEWAY_SERVER_CAPS`）是隐式契约
- 页面间状态共享通过 `ApplicationContext`，新增全局状态需修改 context
