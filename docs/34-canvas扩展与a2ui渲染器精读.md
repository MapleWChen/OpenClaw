---
title: canvas 扩展与 a2ui 渲染器精读
summary: Canvas 扩展模块精读：A2UI JSONL 渲染器托管、board-widget 注册、widget-presenter 设备展示、canvas tool（present/hide/navigate）、node-eligibility macOS 筛选、hosted widget 路由
status: 有效
type: 报告
updated: 2026-08-29
---

# canvas 扩展与 a2ui 渲染器精读

## 概览

`extensions/canvas/` 是 OpenClaw 的 Canvas 扩展模块，约 20+ 文件、约 2,700 行 TypeScript。它负责在配对的 macOS 设备上展示 hosted widget 文档，核心是 A2UI JSONL 渲染器的托管和 board-widget 注册。

### 文件规模

| 文件 | 行数 | 职责 |
|------|------|------|
| `index.ts` | 82 | 插件入口，注册 board-widget、HTTP 路由、widget-presenter、tool、node CLI |
| `src/host/a2ui.ts` | 84 | A2UI 静态资源 HTTP 服务 |
| `src/host/a2ui-route.ts` | 86 | A2UI HTTP 请求路由 |
| `src/host/a2ui-shared.ts` | 13 | 路径常量（A2UI_PATH、CANVAS_HOST_PATH） |
| `src/host/file-resolver.ts` | 87 | 文件解析（安全路径检查） |
| `src/a2ui-jsonl.ts` | 113 | A2UI JSONL 验证（v0.8/v0.9 双版本） |
| `src/board-widget.ts` | 54 | board-widget 注册（JSONL 验证 + 文档组合） |
| `src/widget-presenter.ts` | 106 | widget-presenter（设备选择 + 展示） |
| `src/tool.ts` | 114 | Agent-facing Canvas tool（present/hide/navigate） |
| `src/tool-schema.ts` | 28 | Canvas tool schema |
| `src/node-eligibility.ts` | 41 | macOS node 筛选 |
| `src/config.ts` | 63 | 配置解析（启用/禁用） |

## A2UI JSONL 渲染器

### 版本支持

```typescript
const A2UI_V08_ACTION_KEYS = ["beginRendering", "surfaceUpdate", "dataModelUpdate", "deleteSurface"] as const;
const A2UI_V09_ACTION_KEYS = ["createSurface", "updateComponents", "updateDataModel", "deleteSurface"] as const;
```

支持 A2UI v0.8 和 v0.9 两种消息格式。

### JSONL 验证

```typescript
function validateA2UIJsonl(jsonl: string) {
  const lines = jsonl.split(/\r?\n/);
  // 1. 每行必须是 JSON 对象
  // 2. 必须恰好一个 action key
  // 3. v0.8 不能有 version 字段
  // 4. v0.9 必须有 version: "v0.9"
  // 5. 不能混合 v0.8 和 v0.9
}
```

**设计要点**：
- v0.8 无版本标识，通过 action key 区分
- v0.9 每条消息必须有 `version: "v0.9"`
- 混合版本报错
- 使用 `A2uiV09MessageSchema`（来自 `@a2ui/web_core/v0_9`）严格校验

## Board Widget 注册

### canvasA2UIBoardWidgetKind

```typescript
export const canvasA2UIBoardWidgetKind = {
  kind: "a2ui",
  label: "A2UI",
  resources: {
    surface: "canvas",
    paths: [A2UI_V08_BUNDLE_PATH, A2UI_V09_BUNDLE_PATH],
  },
  validateSource(source) {
    validateSupportedA2UIJsonl(source);
  },
  composeDocument({ source, resourceUrls, promptGranted }) {
    const parsed = validateSupportedA2UIJsonl(source);
    const bundlePath = parsed.version === "v0.9" ? A2UI_V09_BUNDLE_PATH : A2UI_V08_BUNDLE_PATH;
    const bundleUrl = resourceUrls[bundlePath];
    return `${bootScript(parsed.messages, promptGranted)}<style>...</style><openclaw-a2ui-host></openclaw-a2ui-host>${resourceScript(bundlePath, bundleUrl)}`;
  },
};
```

**设计要点**：
- 注册为 board widget content kind
- 自动检测版本并选择对应 bundle
- `bootScript` 将 messages 和 actionTier 注入 `globalThis.openclawA2UIBoot`
- `promptGranted` 控制 action tier（"prompt" 或 "state"）

## A2UI 资源托管

### 路径解析

```typescript
const A2UI_PATH = "/__openclaw__/a2ui";
const CANVAS_HOST_PATH = "/__openclaw__/canvas";
```

候选路径：
1. `a2ui/`（相对源码）
2. `canvas-host/a2ui/`（dist 布局）
3. `process.argv[1]` 目录下的 `a2ui/`
4. `process.cwd()` 下的 `extensions/canvas/src/host/a2ui`
5. `process.cwd()` 下的 `dist/canvas-host/a2ui`

### 安全限制

```typescript
if (req.method !== "GET" && req.method !== "HEAD") {
  res.statusCode = 405;
  res.end("Method Not Allowed");
  return true;
}
```

只允许 GET/HEAD，禁止写入。

## Widget Presenter

### 设备选择

```typescript
async function selectCanvasNode(nodesRuntime: PluginRuntime["nodes"]): Promise<CanvasRuntimeNode | null> {
  const { nodes } = await nodesRuntime.list({ connected: true });
  return selectDefaultNodeFromList(nodes.filter(isEligibleCanvasNode), {
    capability: "canvas",
    fallback: "first",
    preferLocalMac: true,
  });
}
```

**设计要点**：
- 只选择 connected + macOS + 支持 `canvas.present` 的 node
- `preferLocalMac: true` 优先选择本地 Mac
- `fallback: "first"` 多个候选时选择第一个

### 展示流程

```typescript
async present({ document, context }) {
  const node = await selectCanvasNode(nodesRuntime);
  await nodesRuntime.invoke({
    nodeId: node.nodeId,
    command: CANVAS_PRESENT_COMMAND,
    params: { url: document.hostedUrl },
    timeoutMs: DEFAULT_CANVAS_NODE_INVOKE_TIMEOUT_MS,  // 30s
    idempotencyKey: randomUUID(),
    ...(context.sessionKey ? { sessionKey: context.sessionKey } : {}),
  });
}
```

## Canvas Tool

### 动作

| Action | 说明 | 参数 |
|--------|------|------|
| `present` | 展示 widget | target/url, x, y, width, height |
| `hide` | 隐藏 widget | - |
| `navigate` | 导航到 URL | target/url (required) |

### 执行流程

```
execute(args)
  ├─ 解析 action
  ├─ 读取 gatewayUrl/gatewayToken/timeoutMs/node
  ├─ resolveCanvasNode() → 筛选 eligible macOS node
  ├─ 调用 node.invoke(command, params)
  │   ├─ canvas.present → { url, placement? }
  │   ├─ canvas.hide → undefined
  │   └─ canvas.navigate → { url }
  └─ 返回 jsonResult
```

**设计要点**：
- `timeoutMs` 默认 30 秒
- `transportTimeoutMs` = timeoutMs + 10s grace（保留节点查找预算）
- `idempotencyKey` 随机 UUID 确保幂等

## Node Eligibility

### 筛选条件

```typescript
export function isEligibleCanvasNode(node: CanvasNodeDescriptor): boolean {
  const commands = node.invocableCommands ?? node.commands ?? [];
  return (
    node.platform === "macos" &&
    node.connected === true &&
    commands.includes(CANVAS_PRESENT_COMMAND)
  );
}
```

**硬约束**：
- 平台必须是 macOS
- 必须 connected
- 必须支持 `canvas.present` 命令

## 可二次开发性

**中高**。Canvas 扩展架构清晰，分层明确：

### 扩展点
1. **新增 widget type**：在 `index.ts` 注册新的 `boardWidgetContentKind`
2. **自定义 A2UI 版本**：在 `a2ui-jsonl.ts` 添加新版本验证
3. **新增 canvas action**：在 `tool.ts` 添加新 case
4. **自定义 node 筛选**：在 `node-eligibility.ts` 修改筛选条件
5. **HTTP 路由扩展**：在 `http-route.ts` 添加新端点

### 限制
- 强依赖 macOS 设备（node eligibility 硬编码 `platform === "macos"`）
- A2UI 格式是外部契约（来自 `@a2ui/web_core`）
- Widget presenter 只支持 node_panel 目标
