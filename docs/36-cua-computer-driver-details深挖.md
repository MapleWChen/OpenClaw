---
title: cua-computer driver details 深挖
summary: CUA Computer 扩展 driver 细节深挖：MCP driver client（stdio JSON-RPC 子进程协议）、CuaMcpProxyClient/CuaMcpDriverSession 双类架构、platformActions 平台差异、driver-result 结果投影（window/browser/observation）、frame 引用管理（generation 绑定/opaqueRef）、commands 动作路由与 PromiseQueue 串行化
status: 有效
type: 报告
updated: 2026-08-29
---

# cua-computer driver details 深挖

## 概览

`extensions/cua-computer/src/` 的 driver 层由 5 个核心文件构成，实现了 CUA Computer Use v2 的完整驱动抽象：MCP 子进程通信、平台动作映射、结果投影、帧状态管理和动作路由。

### 文件规模

| 文件 | 行数 | 职责 |
|------|------|------|
| `mcp-driver-client.ts` | 666 | MCP 子进程通信（stdio JSON-RPC） |
| `driver-result.ts` | 705 | 结果投影（window/browser/observation） |
| `frame.ts` | 429 | 帧状态与引用管理 |
| `commands.ts` | 631 | 动作路由与 PromiseQueue 串行化 |
| `driver-client.ts` | 445 | CuaDriverSession 抽象层 |

## MCP Driver Client（666 行）

### 架构：双类设计

```typescript
// 1. CuaMcpProxyClient：子进程生命周期管理
class CuaMcpProxyClient {
  private readonly child: ChildProcessWithoutNullStreams;
  private readonly pending = new Map<number, PendingRequest>();
  private readonly ready: Promise<void>;
  private nextId = 0;
  // ...
}

// 2. McpCuaDriverSession：CuaDriverSession 接口实现
class McpCuaDriverSession implements CuaDriverSession {
  readonly generation = randomUUID();
  private readonly publicSession = `openclaw-${randomUUID()}`;
  private startPromise: Promise<void> | undefined;
  private started = false;
  // ...
}
```

**职责分离**：
- `CuaMcpProxyClient`：管理子进程、stdio 通信、请求/响应映射、超时控制
- `McpCuaDriverSession`：管理 session 生命周期、动作调用、dispose

### 子进程启动

```typescript
constructor(binaryPath: string, socketPath: string, env: NodeJS.ProcessEnv) {
  const proxyEnvironment = { ...env };
  for (const key of Object.keys(proxyEnvironment)) {
    if (key.startsWith("CUA_DRIVER_") || key === "CUA_TELEMETRY_ENABLED") {
      delete proxyEnvironment[key];
    }
  }
  this.child = spawn(binaryPath, ["mcp", "--embedded", "--socket", socketPath], {
    env: {
      ...proxyEnvironment,
      CUA_DRIVER_RS_TELEMETRY_ENABLED: "false",
      CUA_DRIVER_RS_UPDATE_CHECK: "false",
    },
    stdio: ["pipe", "pipe", "pipe"],
  });
}
```

**设计要点**：
- 清除 `CUA_DRIVER_*` 和 `CUA_TELEMETRY_ENABLED` 环境变量，防止子进程继承
- 禁用 telemetry 和 update check
- 使用 stdio pipe 通信（非 socket）

### JSON-RPC 协议

```typescript
const MCP_PROTOCOL_VERSION = "2025-06-18";
const MCP_STARTUP_TIMEOUT_MS = 10_000;
const MCP_REQUEST_TIMEOUT_MS = 120_000;
const MCP_SHUTDOWN_TIMEOUT_MS = 2_000;
const MAX_MCP_LINE_BYTES = 256 * 1024 * 1024;  // 256 MB
const MAX_PENDING_REQUESTS = 64;
```

**协议流程**：
```
1. 发送 initialize 请求
   { jsonrpc: "2.0", id: 1, method: "initialize", params: { protocolVersion, capabilities, clientInfo } }
2. 接收 initialize 响应
3. 发送 notifications/initialized
4. 发送 tools/call 请求（带 session ID）
5. 接收 tools/call 响应
```

### 请求管理

```typescript
private request(method: string, params: Record<string, unknown>, timeoutMs: number, signal?: AbortSignal): Promise<unknown> {
  if (this.failure) return Promise.reject(this.failure);
  if (this.stopped) return Promise.reject(driverUnavailable("CUA MCP proxy is stopping"));
  if (signal?.aborted) return Promise.reject(driverUnavailable("CUA MCP request was cancelled", signal.reason));
  if (this.pending.size >= MAX_PENDING_REQUESTS) return Promise.reject(driverUnavailable("CUA MCP proxy has too many pending requests"));
  
  const id = ++this.nextId;
  return new Promise((resolve, reject) => {
    const timer = setTimeout(() => { ... }, timeoutMs);
    const pending: PendingRequest = { resolve, reject, timer, signal };
    if (signal) {
      pending.onAbort = () => this.fail(driverUnavailable("CUA MCP request was cancelled", signal.reason));
      signal.addEventListener("abort", pending.onAbort, { once: true });
    }
    this.pending.set(id, pending);
    this.write({ jsonrpc: "2.0", id, method, params });
  });
}
```

**设计要点**：
- 每个请求分配递增 ID
- pending map 管理未完成请求
- 超时自动 reject
- AbortSignal 支持取消

### 响应解析

```typescript
private handleStdout(chunk: Buffer): void {
  this.stdout = Buffer.concat([this.stdout, chunk]);
  while (true) {
    const newline = this.stdout.indexOf(0x0a);
    if (newline < 0) return;
    const line = this.stdout.subarray(0, newline);
    this.stdout = this.stdout.subarray(newline + 1);
    const response = JSON.parse(line.toString("utf8")) as JsonRpcResponse;
    const pending = this.pending.get(response.id);
    if (!pending) continue;
    this.pending.delete(response.id);
    if (response.error) {
      pending.reject(driverProtocolError(`CUA MCP request failed: ${response.error.message}`));
    } else {
      pending.resolve(response.result);
    }
  }
}
```

**设计要点**：
- 行分隔 JSON（每行一个 JSON 对象）
- 自动匹配响应 ID 到 pending 请求
- 超过 `MAX_MCP_LINE_BYTES` 报错

### Session 管理

```typescript
private async ensureStarted(signal?: AbortSignal): Promise<void> {
  if (!this.startPromise) {
    const start = this.client
      .callTool("start_session", { session: this.publicSession }, signal)
      .then((result) => {
        if (result.isError) throw new Error(result.text || "CUA MCP start_session failed");
        this.started = true;
      });
    this.startPromise = start;
    try { await start; } catch (error) { ... }
  }
  await this.startPromise;
}

private async sessionTool(name: string, args: Record<string, unknown>, signal?: AbortSignal): Promise<CuaToolResult> {
  await this.ensureStarted(signal);
  return await this.client.callTool(name, { ...args, session: this.publicSession }, signal);
}
```

**设计要点**：
- 懒启动：首次调用时创建 session
- `publicSession`：`openclaw-{uuid}`，用于标识会话
- 所有工具调用自动注入 session ID

## Driver Result 投影（705 行）

### platformActions 平台差异

```typescript
export function platformActions(platform: NodeJS.Platform): ComputerUseV2ActionName[] {
  return CUA_COMMON_ACTION_NAMES.filter(
    (action) => platform === "linux" || (action !== "left_mouse_down" && action !== "left_mouse_up")
  ) as ComputerUseV2ActionName[];
}
```

**设计要点**：
- Linux 支持所有动作
- macOS/Windows 不支持 `left_mouse_down` 和 `left_mouse_up`（平台限制）

### 结果映射

```typescript
function driverEffect(result: CuaToolResult): ComputerActResult["effect"] | undefined {
  switch (Number(result.action?.effect)) {
    case 0: return "confirmed";
    case 1: case 2: return "unverifiable";
    case 3: return "suspected_noop";
    case 4: throw new Error("COMPUTER_REFUSED_action_refused: CUA Driver refused the action");
    default: return undefined;
  }
}
```

**设计要点**：
- CUA Driver 数字枚举 → v2 字符串枚举
- effect 0 = confirmed, 1/2 = unverifiable, 3 = suspected_noop, 4 = refused

### Window Observation

```typescript
export function windowObservation(result: CuaToolState, state: CuaFrameState, windowRef: string): ComputerActResult {
  const structured = projectedToolDetails(result, "get_window_state");
  const observation = issueObservation(state, windowRef);
  // 1. 解析 elements（最多 2000 个）
  // 2. 提取 PNG 截图
  // 3. 构建 observation 对象
  return { ...action, observation: { kind: "window", base64, width, height, observationId, elements } };
}
```

**设计要点**：
- `issueObservation` 创建新 observation，使旧 element tokens 失效
- 元素限制 2000 个，超出截断
- PNG 截图 canonicalize base64

### Browser Observation

```typescript
export function browserObservation(result: CuaToolResult, state: CuaFrameState, target: { browserRef, pageRef, targetId, tabId }): ComputerActResult {
  const structured = projectedToolDetails(result, "get_browser_state");
  // 1. 解析 refs 和 content_refs
  // 2. 去重（seen set）
  // 3. 限制 2000 个元素
  // 4. 提取 PNG 截图
  return { observation: { kind: "browser", ... }, details: { browserRef, pageRef, elements, ... } };
}
```

**设计要点**：
- `refs`（action refs）和 `content_refs`（content refs）分别处理
- 去重防止同一 ref 重复
- 支持 semantic snapshot（`projectSemanticBrowserSnapshot`）

## Frame 引用管理（429 行）

### 核心数据结构

```typescript
type CuaFrameState = {
  generation: string;
  lastFrame?: CuaLastFrame;
  apps?: Map<string, CuaAppTarget>;
  windows?: Map<string, CuaWindowTarget>;
  observation?: CuaObservationState;
  browsers?: Map<string, CuaBrowserTarget>;
  pages?: Map<string, CuaPageTarget>;
  browserObservation?: CuaBrowserObservationState;
  dialog?: CuaDialogState;
};
```

### Generation 绑定

```typescript
export function adoptGeneration(state: CuaFrameState, generation: string): void {
  if (state.generation !== generation) {
    // Native session replacement invalidates every authority-bearing reference
    state.lastFrame = undefined;
    state.apps = undefined;
    state.windows = undefined;
    state.observation = undefined;
    state.browsers = undefined;
    state.pages = undefined;
    state.browserObservation = undefined;
    state.dialog = undefined;
  }
  state.generation = generation;
}
```

**设计要点**：
- Native session 替换时，所有引用失效
- 即使相同 window ids 和 display geometry 重现，也视为新 session

### Frame 验证

```typescript
export function issueFrame(state: CuaFrameState, geometry: CuaDesktopGeometry, delivered: { width: number; height: number }): string {
  const digest = createHash("sha256")
    .update(JSON.stringify([state.generation, geometry.platform, geometry.display, geometry.screenWidth, geometry.screenHeight, geometry.scaleFactor, geometry.screenshotWidth, geometry.screenshotHeight]))
    .digest("hex");
  const id = `cua:v1:${digest}`;
  state.lastFrame = { id, nativeWidth: geometry.screenshotWidth, nativeHeight: geometry.screenshotHeight, deliveredWidth: delivered.width, deliveredHeight: delivered.height, geometry: { width: geometry.screenWidth, height: geometry.screenHeight, scaleFactor: geometry.scaleFactor } };
  return id;
}

export function verifyFrame(state: CuaFrameState, echoedId: string | undefined, currentScreenSize: CuaScreenSize): CuaLastFrame {
  const frame = state.lastFrame;
  if (!frame || !echoedId || echoedId !== frame.id) throw staleFrame("the coordinate frame is missing or no longer current");
  const geometryMatches = currentScreenSize.width === frame.geometry.width && currentScreenSize.height === frame.geometry.height && currentScreenSize.scaleFactor === frame.geometry.scaleFactor;
  if (!geometryMatches) throw staleFrame("the primary display geometry changed");
  return frame;
}
```

**设计要点**：
- Frame ID = SHA256(generation + geometry)
- 验证时检查 ID 匹配和 geometry 未变
- Geometry 变化时失效 frame

### Opaque Ref 系统

```typescript
function opaqueRef(kind: "app" | "window" | "observation" | "element" | "browser" | "page" | "dialog"): string {
  return `cua:v2:${kind}:${randomUUID()}`;
}
```

**设计要点**：
- 所有引用都是 `cua:v2:{kind}:{uuid}` 格式
- 通过 Map 存储和解析
- `issueWindowRef` 合并相同 pid+windowId 的引用

## Commands 动作路由（631 行）

### PromiseQueue 串行化

```typescript
class PromiseQueue {
  private tail: Promise<void> = Promise.resolve();

  async run<T>(operation: () => Promise<T>): Promise<T> {
    const previous = this.tail;
    let release = () => {};
    this.tail = new Promise<void>((resolve) => { release = resolve; });
    await previous;
    try { return await operation(); }
    finally { release(); }
  }
}
```

**设计要点**：
- 严格 FIFO 串行化
- 每个操作等待前一个完成
- 确保 frame state 和 observation 一致性

### handleDesktopAct

```typescript
async function handleDesktopAct(driver, frameState, params, signal): Promise<string> {
  if (!CUA_WIRE_ACTION_NAMES.includes(params.action)) throw new Error(`COMPUTER_UNSUPPORTED_ACTION: ${params.action}`);
  assertPrimaryDisplay(params.screenIndex);
  
  // 不支持的动作
  if (["hold_key", "left_mouse_down", "left_mouse_up"].includes(params.action)) {
    throw new Error(`COMPUTER_UNSUPPORTED_ACTION: ${params.action}`);
  }

  switch (params.action) {
    case "type": await driver.typeText(params.text, signal); break;
    case "key": await driver.pressKey(parseKeyChord(params.keys), signal); break;
    case "scroll": 
      const frame = await currentFrame(driver, frameState, params, signal);
      const point = scalePoint(frame, params.x, params.y, params.action);
      await driver.scroll({ direction, amount: BigInt(min(50, params.scrollAmount ?? 3)), ...point }, signal);
      break;
    default:
      const frame = await currentFrame(driver, frameState, params, signal);
      switch (params.action) {
        case "left_click": await driver.click(clickArgs(frame, params, ClickButton.Left, 1), signal); break;
        case "right_click": await driver.click(clickArgs(frame, params, ClickButton.Right, 1), signal); break;
        case "double_click": await driver.click(clickArgs(frame, params, ClickButton.Left, 2), signal); break;
        case "triple_click": await driver.click(clickArgs(frame, params, ClickButton.Left, 3), signal); break;
        case "mouse_move": await driver.moveCursor(scalePoint(frame, params.x, params.y, params.action), signal); break;
        case "left_click_drag": await driver.drag({ fromX: from.x, fromY: from.y, toX: to.x, toY: to.y, durationMs: BigInt(min(10_000, params.durationMs ?? 0)) }, signal); break;
      }
  }
  return JSON.stringify({ ok: true });
}
```

**设计要点**：
- `type`/`key` 不需要 frame 授权
- `scroll`/click/drag 需要 frame 授权（`currentFrame`）
- drag duration 上限 10 秒（CUA 限制）
- 不支持 modifier-held drag

### createCuaComputerProvider

```typescript
export function createCuaComputerProvider(options: CuaComputerProviderOptions = {}): ComputerUseProvider {
  const platform = options.platform ?? process.platform;
  const macOsEndpoint = platform === "darwin" ? resolveMacOsMcpEndpoint(env) : undefined;
  
  return {
    id: "cua-computer",
    capabilities: () => ({
      contractVersion: 2,
      provider: { id: "cua-computer", generation: `cua-computer-v2:${availabilityDriver().generation}` },
      actions: platformActions(platform),
      targets: ["screen", "window", "element", "browser"],
      deliveryModes: ["background", "foreground"],
      observations: ["image", "accessibility", "browser"],
      features: { recording: true, agentCursor: false, multiDisplay: false },
    }),
    isAvailable: () => macOsEndpoint !== undefined || (isSupportedPlatform && availabilityDriver().isAvailable()),
    watchAvailability: (_context, onChange) => { ... },
    openExecution: () => { ... },
  };
}
```

**设计要点**：
- macOS 通过 `OPENCLAW_CUA_DRIVER_ENDPOINT` 获取 app-provided endpoint
- Windows/Linux 通过 `createCuaDriver()` 创建 driver
- `watchAvailability` 每 5 秒轮询可用性
- `openExecution` 返回 PromiseQueue 串行化的 execution context

## 可二次开发性

**中高**。CUA driver 层架构清晰，分层明确：

### 扩展点
1. **新增平台**：在 `platformActions` 和 `commands.ts` 添加平台特定逻辑
2. **自定义动作**：在 `handleDesktopAct` 添加新 action handler
3. **结果投影**：在 `driver-result.ts` 添加新的 projection 函数
4. **Frame 管理**：在 `frame.ts` 修改引用管理策略
5. **MCP 协议**：在 `mcp-driver-client.ts` 修改通信协议

### 限制
- 强依赖 @trycua/cua-driver SDK（v0.19.3 pinned）
- v2 契约是硬编码的，无向后兼容
- PromiseQueue 确保串行化，无法并行执行动作
- macOS TCC 权限是系统级限制
