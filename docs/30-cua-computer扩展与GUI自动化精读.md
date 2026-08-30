---
title: cua-computer 扩展与 GUI 自动化精读
summary: CUA Computer 扩展模块精读：Computer Use v2 契约、CUA/Peekaboo 双 provider 适配层、MCP driver client、driver artifact 管理、frame 坐标缩放、node-invoke-policy
status: 有效
type: 报告
updated: 2026-08-29
---

# cua-computer 扩展与 GUI 自动化精读

## 概览

`extensions/cua-computer/` 是 OpenClaw 的 Computer Use Agent（CUA）扩展，约 30+ 文件、约 6,000 行 TypeScript。它实现了 `computer.act` v2 契约，通过 @trycua/cua-driver SDK 提供跨平台的 GUI 自动化能力（macOS/Windows/Linux）。

### 文件规模

| 文件 | 行数 | 职责 |
|------|------|------|
| `driver-client.ts` | 445 | CuaDriverSession 抽象层 |
| `driver-result.ts` | 704 | 平台特定动作映射（platformActions） |
| `mcp-driver-client.ts` | 666 | MCP 协议 driver client |
| `commands.ts` | 631 | computer.act v2 命令处理 |
| `frame.ts` | 428 | 帧状态管理（adoptGeneration/issueFrame/verifyFrame） |
| `window-actions.ts` | 455 | 窗口特定动作 |
| `actions.ts` | 139 | 按键/坐标标准化 |
| `recording-actions.ts` | 246 | 录制动作 |
| `execution-resources.ts` | 223 | 执行资源管理 |
| `driver-artifacts.ts` | ~200 | driver 二进制管理 |

## Computer Use v2 契约

### 设计原则

```
Model ── one computer tool (typed v2 actions, capability-filtered)
  Gateway (cloud OK) ── node.invoke("computer.act") over node protocol
    Desktop node
      node-host provider seam (one registration for screen.snapshot + computer.act)
        ├─ CUA adapter ── cua-driver mcp ──socket── cua-driver serve --embedded
        └─ Peekaboo adapter ── peekaboo mcp / PeekabooAutomationKit (macOS only)
```

**关键不变性**：
- Frame/observation binding：`displayFrameId` → v2 `observationId` + `elementRef`，generation-scoped
- Dangerous command arming
- Pairing approval
- Serialized actions
- Model-only screenshots
- Cancellation releases held input

### v2 动作联合

```typescript
const CUA_WIRE_ACTION_NAMES = COMPUTER_USE_V2_ACTION_NAMES.slice(1, 14);
```

包含：`click`、`double_click`、`right_click`、`scroll`、`drag`、`mouse_drag`、`parallel_mouse_drag`、`move_cursor`、`mouse_button_down`、`mouse_button_up`、`type_text`、`type_text_chars`、`press_key`、`hotkey`、`set_value`、`set_window_frame`、`invoke_menu`、`browser_click`、`browser_pointer`、`browser_type`。

## CuaDriverSession 抽象层

### 接口

```typescript
export interface CuaDriverSession {
  readonly generation: string;
  isAvailable(): boolean;
  resetAvailabilityCache(): void;
  callTool(name: string, args: Record<string, unknown>, signal?: AbortSignal): Promise<CuaToolResult>;
  getCursorPosition(signal?: AbortSignal): Promise<CuaToolResult>;
  escalateScope(reason: EscalationReason, signal?: AbortSignal): Promise<CuaSessionState>;
  getDesktopState(signal?: AbortSignal): Promise<CuaToolResult>;
  getScreenSize(signal?: AbortSignal): Promise<CuaToolResult>;
  click(input: { x: number; y: number; button: ClickButton; count: number }, signal?: AbortSignal): Promise<CuaToolResult>;
  drag(input: { fromX: number; fromY: number; toX: number; toY: number; durationMs?: bigint }, signal?: AbortSignal): Promise<CuaToolResult>;
  moveCursor(input: { x: number; y: number }, signal?: AbortSignal): Promise<CuaToolResult>;
  scroll(input: { x: number; y: number; direction: ScrollDirection; amount: bigint }, signal?: AbortSignal): Promise<CuaToolResult>;
  typeText(text: string, signal?: AbortSignal): Promise<CuaToolResult>;
  pressKey(input: { key: string; modifiers: string[] }, signal?: AbortSignal): Promise<CuaToolResult>;
  dispose(): Promise<void>;
}
```

### DirectCuaDriverSession

```typescript
class DirectCuaDriverSession implements CuaDriverSession {
  readonly generation = randomUUID();
  private readonly runtime: CuaDriverLike;
  private readonly session: CuaDriverSessionLike;
  private readonly publicSession = `openclaw-${randomUUID()}`;
  private readonly desktopTarget: ActionTarget;
  // ...
}
```

**设计要点**：
- `generation`：UUID，用于 frame/observation binding
- `publicSession`：`openclaw-{uuid}`，用于日志和调试
- `desktopTarget`：`{ kind: "desktop", display_id: "primary" }`

## MCP Driver Client

### 协议常量

```typescript
const MCP_PROTOCOL_VERSION = "2025-06-18";
const MCP_STARTUP_TIMEOUT_MS = 10_000;
const MCP_REQUEST_TIMEOUT_MS = 120_000;
const MCP_SHUTDOWN_TIMEOUT_MS = 2_000;
const MAX_MCP_LINE_BYTES = 256 * 1024 * 1024;  // 256 MB
const MAX_PENDING_REQUESTS = 64;
const MAX_STDERR_BYTES = 32 * 1024;
```

### 通信流程

```
createCuaMcpDriver()
  ├─ spawn cua-driver mcp 子进程
  ├─ 发送 initialize 请求
  ├─ 发送 initialized 通知
  └─ 返回 McpDriverClient
      ├─ callTool(name, args) → JSON-RPC over stdio
      ├─ getCursorPosition()
      ├─ getDesktopState()
      └─ dispose()
```

### 动作结果映射

```typescript
function mcpActionResult(tool: string, structured: unknown): ActionResult | undefined {
  if (!ACTION_RESULT_TOOLS.has(tool)) return undefined;
  const value = record(structured);
  const delivery = record(value.delivery);
  const escalation = record(value.escalation);
  const evidence = Array.isArray(value.evidence) ? value.evidence : undefined;
  return {
    effect: mappedEnum(value.effect, ["confirmed", "partial", "unverifiable", "suspected_noop", "refused"], "action effect"),
    delivery: mappedEnum(delivery?.kind, ["confirmed", "unverifiable", "refused", "background_unavailable", ...], "delivery kind"),
    escalation: mappedEnum(escalation?.kind, ["none", " AxTreePixelMismatch", "BackgroundDeliveryFailed", ...], "escalation kind"),
    evidence,
  };
}
```

**设计要点**：
- `effect`：动作效果（confirmed/partial/unverifiable/suspected_noop/refused）
- `delivery`：投递方式（confirmed/unverifiable/refused/background_unavailable/...）
- `escalation`：升级原因（none/AxTreePixelMismatch/BackgroundDeliveryFailed/...）
- `evidence`：证据数组（截图/元素引用）

## Frame 坐标系统

### scalePoint

```typescript
export function scalePoint(frame: CuaLastFrame, x: number | undefined, y: number | undefined, label: string): { x: number; y: number } {
  if (x === undefined || y === undefined) throw new Error(`COMPUTER_INVALID_REQUEST: ${label} coordinates are required`);
  if (x >= frame.deliveredWidth || y >= frame.deliveredHeight) throw new Error(`coordinates are outside the captured primary-display frame`);
  return {
    x: Math.min(frame.nativeWidth - 1, Math.round((x * frame.nativeWidth) / frame.deliveredWidth)),
    y: Math.min(frame.nativeHeight - 1, Math.round((y * frame.nativeHeight) / frame.deliveredHeight)),
  };
}
```

**设计要点**：
- 模型输出的坐标基于 `deliveredWidth/deliveredHeight`（可能是缩小后的截图）
- 运行时缩放到 `nativeWidth/nativeHeight`（实际屏幕分辨率）
- 防止坐标越界

## Driver Artifact 管理

### 验证

```typescript
export function verifyInstalledCuaDriverArtifacts(params: {
  expected: DriverArtifactResolution;
  installDir: string;
}): Promise<DriverArtifactVerificationResult>
```

**设计要点**：
- 验证已安装 driver 的完整性
- 支持 digest-pinned 下载（Windows/Linux）
- macOS 直接 bundle 在 app 内（38 MB universal binary）

## 可二次开发性

**中高**。CUA 扩展模块架构清晰：

### 扩展点
1. **新增 provider**：实现 `ComputerUseProvider` 接口
2. **自定义动作**：在 `commands.ts` 添加新 action handler
3. **平台适配**：在 `driver-result.ts` 添加平台特定逻辑
4. **录制功能**：扩展 `recording-actions.ts`
5. **窗口管理**：在 `window-actions.ts` 添加新窗口操作

### 限制
- 强依赖 @trycua/cua-driver SDK，版本 pinned（0.19.3）
- v2 契约是硬编码的，无向后兼容
- macOS TCC 权限是系统级限制，无法通过代码绕过
