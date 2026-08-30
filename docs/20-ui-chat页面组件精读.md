---
title: ui/chat 页面组件精读
summary: Control UI chat 页面的核心组件精读：chat-composer-capability-host、chat-gateway、chat-history 数据流与 Lit 渲染模式
status: 有效
type: 报告
updated: 2026-08-29
---

# ui/chat 页面组件精读

## 概览

`ui/src/pages/chat/` 是 Control UI 最复杂的页面模块，共 50+ 文件、约 7000 行 TypeScript。它负责将 Gateway 的 WebSocket 事件流（session projection、assistant stream、tool call、approval 等） reconcile 为 Chat 界面的状态，并处理用户输入、MCP 能力管理、消息历史加载等。

核心文件规模：

| 文件 | 行数 | 职责 |
|------|------|------|
| `chat-history.ts` | 2141 | 消息加载、session projection 订阅、重试与启动阶段 |
| `chat-gateway.ts` | 537 | Gateway 事件 → Chat 状态 reconcile |
| `chat-composer-capability-host.ts` | 610 | MCP server 添加/配置、工具能力管理 |
| `stream-reconciliation.ts` | 603 | assistant stream 的尾状态合并与显示 |
| `run-lifecycle.ts` | 675 | chat run 生命周期状态机 |
| `stream-segment-pruning.ts` | 248 | 流段剪枝（历史替换后清理） |

## chat-composer-capability-host

### 核心职责

`ChatComposerCapabilityHost` 类管理 composer（输入框区域）的 MCP 能力配置。它实现了：
- **MCP Server 添加流程**：区分 `session` 和 `everywhere` 两种 scope
- **配置指纹校验**：`activeConfigFingerprint()` 通过 config hash 或 fallback 到完整 runtimeConfig.mcp.servers JSON 字符串，检测配置变更
- **有效工具加载**：`loadToolsEffective()` 获取当前 session 有效的工具列表，包含 tool overrides
- **技能目录**：`ComposerSkillCatalog` 管理可用 skill 的展示

### MCP Server 添加流程（静态精读）

```
addMcpServer(options)
  ├─ scope === "everywhere"
  │   └─ patchGlobal(config) → 直接返回
  ├─ scope === "session"
  │   ├─ patchGlobal(config, enabled: false) → 先全局注册但禁用
  │   ├─ loadSessionOverrides()
  │   └─ patchSession(nextOverrides) → 激活 session 级
  └─ 返回 CapabilityMutationResult { ok, error, stage }
```

关键设计：
- **全局先注册再激活**：session scope 的 MCP server 先在全局配置中注册（但 `enabled: false`），再通过 session tool overrides 激活。避免全局启用不需要的 server。
- **双阶段错误处理**：`stage: "config"` 或 `"session"` 区分错误发生在哪个阶段。

### 工具能力变更响应

类内部维护：
- `effectiveTools` + `effectiveToolsErrorKey` + `effectiveToolsRequest`：缓存有效工具请求
- `patchTokens`：Map<string, symbol> 用于取消过时的请求
- `connectionEpoch`：Gateway 重连时失效缓存

## chat-gateway

### 核心职责

`chat-gateway.ts` 是 Chat 页面与 Gateway 之间的**事件协调器**。它监听 Gateway 的 WebSocket 事件，通过 `reduceSessionProjectionRunEvent` 将 run event 映射为 Chat 状态变更。

### 事件处理流程

```
Gateway WS Event
  ├─ handleSessionProjectionUpdate()
  │   └─ reduceSessionProjectionRunEvent()
  │       ├─ hasSessionProjectionAcceptedFinal() → 判断 run 是否完成
  │       ├─ terminalMessageReplacesVisibleStream() → 终态消息替换流
  │       └─ materializeVisibleAssistantStreamMessages() → 可见流消息物化
  ├─ handleAssistantStreamDelta()
  │   └─ resolveDeltaChatStreamText()
  │       ├─ payload.replace === true → 完全替换
  │       └─ 前缀匹配 + delta 追加
  └─ handleToolCall()
      └─ clearToolStreamSegments() → 工具调用时清理流
```

### 消息规范化

`normalizeAssistantMessage()` 是三态归一化器：
- **required + caseSensitive + requireContentArray**：用于 tool call 结果（严格）
- **optional + allowTextField**：用于最终消息（宽松，兼容旧版 `text` 字段）

### 错误标记处理

`stripChatErrorMarker()` 去除 `⚠️` 前缀，`normalizeChatErrorComparisonText()` 标准化错误文本用于比较。

## chat-history 数据流

`chat-history.ts`（2141 行）是 Chat 页面的**数据加载核心**。

### 启动阶段

```
resolveChatSessionSnapshot()
  ├─ 检查 isRetryableStartupUnavailable()
  ├─ resolveStartupRetryDelayMs() → 指数退避重试
  ├─ 加载 session projection
  ├─ 应用历史消息
  └─ publishChatSessionProjectionMessages() → 触发 UI 更新
```

### 消息加载策略

- **会话快照缓存**：`session-message-cache.ts` 缓存历史消息，避免重复加载
- **投影归并**：`history-merge.ts` 处理多 run 的消息合并
- **流因果边界**：`stream-causal-boundary.ts` 跟踪 latestPersistedSteerBoundary，确保 streaming 和 history 的一致性
- **流段剪枝**：当 assistant stream 被最终消息替换时，`pruneHistoryReplacedStreamSegments()` 清理被替换的流段

### 隐藏消息规则

`shouldHideAssistantChatMessage()` 判断逻辑：
- `isHiddenAssistantStreamText()`：心跳 ack 等系统消息
- `isSilentReplyStream()`：`NO_REPLY` 静默回复
- 空内容过滤：`isEmptyUserTextOnlyMessage()`

## 架构模式总结

### 状态管理

Chat 页面采用**集中式状态机**而非框架绑定（如 Redux/Vuex）：
- `ChatState` 接口定义完整状态
- 各模块通过 `publishChatSessionProjectionMessages()` 发布状态变更
- `ChatPageHost` 作为宿主协调各模块

### 流处理

Assistant streaming 是 Chat 页面最复杂的部分：
1. **实时流**：Gateway 推送 delta → `resolveDeltaChatStreamText()` 追加
2. **工具调用**：触发 `clearToolStreamSegments()` 清理当前工具流
3. **最终消息**：`terminalMessageReplacesVisibleStream()` 用最终消息替换整个流
4. **历史同步**：`reconcilePersistedAssistantStream()` 确保 DB 历史与 UI 一致

### 性能监控

内置 `performance.ts`：
- `controlUiNowMs()`：高精度时间戳
- `recordControlUiPerformanceEvent()`：记录性能事件
- `roundedControlUiDurationMs()`：取整耗时

## 可二次开发性

**高**。Chat 页面虽然复杂，但模块边界清晰：
- **新增消息类型**：在 `chat-history.ts` 添加 `applySessionMessagePayload()` 分支
- **自定义 streaming 行为**：修改 `stream-reconciliation.ts`
- **composer 扩展**：在 `chat-composer-*` 系列文件中添加 capability
- **主题定制**：`ui/styles/chat/` 下的 CSS 变量

主要风险点：
- 流状态机（stream-reconciliation）逻辑高度耦合，改动需理解 causal boundary 语义
- Gateway 事件格式是隐式契约，升级可能破坏 reconcile 逻辑
