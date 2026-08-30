---
title: Runtime Adapter Relay协议设计深挖
summary: 对 Crabbox Worker 中 Runtime Adapter Relay 协议的完整分析，包含请求/响应格式、限流、超时、身份验证、backpressure 等核心机制。
type: 报告
status: 有效
updated: 2026-08-30
---

# Runtime Adapter Relay协议设计深挖

## 一、协议定位与用途

Runtime Adapter Relay 是 Crabbox Coordinator 与 **Runtime Adapter**（运行时适配器）之间的**轻量级 HTTP 代理协议**。Runtime Adapter 是独立的外部服务，通过 WebSocket 连接到 Coordinator，接收来自前端的 HTTP 请求，转发到 Adapter 处理，再将响应返回。

**典型场景**：
- 前端需要通过 Coordinator 访问 Runtime Adapter 管理的 Workspace API
- 桌面连接（`/connections/desktop`）和原生 VNC（`/connections/native-vnc`）
- Workspace 的创建、查询、删除操作

```
前端 ──HTTP──▶ Coordinator ──WebSocket(JSON)──▶ Runtime Adapter ──HTTP──▶ 实际服务
```

---

## 二、协议格式定义

### 2.1 请求格式（Coordinator → Adapter）

```typescript
type RuntimeAdapterRelayRequest = {
  type: "request";
  id: string;                    // UUID，用于匹配响应
  method: "GET" | "POST" | "DELETE";
  path: string;                  // 代理路径（如 /v1/workspaces/xxx）
  deadlineMs: number;            // 绝对 Unix epoch 截止时间
  headers?: Record<string, string>;
  body?: string;                 // UTF-8 字符串，上限 64KB
};
```

### 2.2 响应格式（Adapter → Coordinator）

```typescript
type RuntimeAdapterRelayResponse = {
  type: "response";
  id: string;                    // 对应请求的 id
  status: number;                // HTTP 状态码 200-599
  headers?: Record<string, string>;  // 仅允许 content-type
  body?: string;                 // UTF-8 字符串，上限 64KB
};
```

### 2.3 错误响应格式

```typescript
function runtimeAdapterRelayError(id: string, status: number, error: string, message: string): RuntimeAdapterRelayResponse {
  return {
    type: "response",
    id,
    status,
    body: JSON.stringify({ error, message }),
  };
}
```

---

## 三、协议常量与限流

| 常量 | 值 | 说明 |
|------|-----|------|
| `runtimeAdapterRelayBodyLimit` | 64KB | 请求/响应 body 上限 |
| `runtimeAdapterRelayFrameLimit` | 512KB | WebSocket 帧大小上限（含 JSON 转义） |
| `runtimeAdapterRelayTimeoutMs` | 14,000ms | 普通请求超时（9s 本地 + 5s 回传） |
| `runtimeAdapterDesktopRelayTimeoutMs` | 150,000ms | 桌面连接默认超时 |
| `runtimeAdapterDesktopRelayMaxTimeoutMs` | 24h35s | 桌面连接最大超时（允许长时运行） |
| `runtimeAdapterTicketTTLSeconds` | 120s | Agent Ticket TTL |
| `runtimeAdapterMaxPendingPerAdapter` | 16 | 单 Adapter 并发请求上限 |
| `runtimeAdapterMaxPendingPerOwner` | 32 | 单 Owner 并发请求上限 |
| `runtimeAdapterMaxPendingGlobal` | 128 | 全局并发请求上限 |
| `runtimeAdapterMaxBufferedBytes` | 1MB | WebSocket 发送缓冲上限（frameLimit × 2） |

**DELETE 请求预留配额**：

| 预留项 | 值 |
|--------|-----|
| `runtimeAdapterReservedDeletesPerAdapter` | 4 |
| `runtimeAdapterReservedDeletesPerOwner` | 8 |
| `runtimeAdapterReservedDeletesGlobal` | 16 |

DELETE 请求在计算限流时享有额外预留配额，确保删除操作不被正常查询阻塞。

---

## 四、协议生命周期

### 4.1 代理路径解析

```typescript
function runtimeAdapterProxyPath(parts: string[]): string | undefined {
  // /v1/workspaces
  // /v1/workspaces/{adapterID}
  // /v1/workspaces/{adapterID}/connections/desktop
  // /v1/workspaces/{adapterID}/connections/native-vnc
}
```

**路径映射规则**：
- `v1/workspaces` → `/v1/workspaces`（仅 POST）
- `v1/workspaces/{id}` → `/v1/workspaces/{id}`（仅 GET/DELETE）
- `v1/workspaces/{id}/connections/desktop` → `/v1/workspaces/{id}/connections/desktop`（仅 POST）
- 其他路径 → 不支持

### 4.2 方法白名单

```typescript
function runtimeAdapterRelayMethodAllowed(method: string, path: string): boolean {
  if (path === "/v1/workspaces") return method === "POST";
  if (path.endsWith("/connections/desktop") || path.endsWith("/connections/native-vnc")) {
    return method === "POST";
  }
  return method === "GET" || method === "DELETE";
}
```

### 4.3 Body 合法性检查

```typescript
function runtimeAdapterRelayBodyAllowed(method: string, path: string, body: string | undefined): boolean {
  return body === undefined || body === "" || (method === "POST" && path === "/v1/workspaces");
}
```

Body 仅允许在 POST `/v1/workspaces` 时携带。

### 4.4 身份验证

```typescript
function runtimeAdapterServiceAuth(request, env, route): AuthContext | undefined {
  const path = runtimeAdapterProxyPath(route);
  if (!path || !runtimeAdapterRelayMethodAllowed(request.method, path)) return undefined;
  const expected = env.CRABBOX_RUNTIME_ADAPTER_TOKEN?.trim();
  if (!expected || !timingSafeEqual(bearerToken(request) ?? "", expected)) return undefined;
  return {
    authorized: true,
    admin: false,
    auth: "bearer",
    owner: env.CRABBOX_RUNTIME_ADAPTER_OWNER || "service@openclaw.org",
    org: env.CRABBOX_RUNTIME_ADAPTER_ORG || env.CRABBOX_DEFAULT_ORG || "openclaw",
  };
}
```

**认证方式**：
- 通过 `Authorization: Bearer {CRABBOX_RUNTIME_ADAPTER_TOKEN}` 认证
- Token 使用 `timingSafeEqual` 防止时序攻击
- 认证成功后 owner/org 从环境变量读取，默认为 `service@openclaw.org` / `openclaw`

---

## 五、请求处理流程

### 5.1 完整处理链

```
1. 路径与方法校验 → runtimeAdapterProxyPath + runtimeAdapterRelayMethodAllowed
2. 身份验证 → runtimeAdapterServiceAuth (Bearer Token)
3. 读取身份记录 → storage.get(runtimeAdapterIdentityKey(adapterID))
4. 身份匹配 → identity.owner/org vs request owner/org
5. Body 读取 → readRuntimeAdapterRelayBody (流式，64KB 上限)
6. Body 合法性 → runtimeAdapterRelayBodyAllowed
7. Agent 连接检查 → runtimeAdapterAgents.get(adapterID)?.readyState === OPEN
8. Attachment 验证 → attachment.kind === "runtime-adapter-agent"
9. 身份一致性检查 → attachment.owner/org === identity.owner/org
10. 限流检查 → runtimeAdapterRelayAtCapacity
11. Backpressure 检查 → bufferedAmount > maxBufferedBytes
12. 截止时间计算 → deadlineMs = min(relayDeadlineMs, now + timeoutMs)
13. 构造请求 → RuntimeAdapterRelayRequest
14. 发送并等待 → agent.send(JSON.stringify(request)) + Promise
15. 响应处理 → 转发响应/错误
```

### 5.2 限流机制

```typescript
private runtimeAdapterRelayAtCapacity(adapterID, identity, method): boolean {
  const isDelete = method === "DELETE";
  // 全局检查
  if (this.runtimeAdapterPending.size >= globalLimit + reserved) return true;
  // Adapter 级别
  const adapterPending = count(adapterID);
  if (adapterPending >= adapterLimit + reserved) return true;
  // Owner 级别
  const ownerPending = count(owner);
  if (ownerPending >= ownerLimit + reserved) return true;
  return false;
}
```

### 5.3 Backpressure 机制

```typescript
const bufferedAmount = agent.bufferedAmount;
if (bufferedAmount > runtimeAdapterMaxBufferedBytes) {
  return { status: 503, headers: { "retry-after": "1" } };
}
```

通过 WebSocket `bufferedAmount` 检测发送缓冲积压，防止 OOM。

### 5.4 超时与截止时间

```typescript
const relayTimeoutMs = runtimeAdapterRelayTimeoutForPath(path, attachment.desktopTimeoutMs);
const maximumDeadlineMs = Date.now() + relayTimeoutMs;
const deadlineMs = relayDeadlineMs === undefined
  ? maximumDeadlineMs
  : Math.min(relayDeadlineMs, maximumDeadlineMs);
```

- 普通请求：14s 超时
- 桌面连接：150s 默认，最大 24h35s
- `deadlineMs` 为绝对时间戳，Adapter 必须在截止前完成工作

### 5.5 Pending 请求管理

```typescript
interface RuntimeAdapterPendingRequest {
  adapterID: string;
  owner: string;
  org: string;
  dispatched: boolean;
  clientSettled: boolean;
  resolve: (result: RuntimeAdapterRelayResult) => void;
  timeout: NodeJS.Timeout;
  signal: AbortSignal;
  abortHandler: () => void;
}
```

**状态机**：
1. `dispatched = false` → 已创建，等待发送
2. `dispatched = true` → 已发送，等待响应
3. `clientSettled = true` → 客户端已取消，忽略后续响应

**清理逻辑**：
- `takeRuntimeAdapterPending`：从 map 移除，清除 timeout 和 abort listener
- `settleRuntimeAdapterPending`：resolve Promise，如果 clientSettled 则忽略
- `cancelRuntimeAdapterPending`：客户端取消，如果未发送则立即 settle 499

---

## 六、响应处理

### 6.1 响应校验

```typescript
function validRuntimeAdapterRelayResponse(value, expectedID): boolean {
  // type === "response"
  // id === expectedID
  // status 是整数 200-599
  // headers 仅允许 content-type，值不超过 256 字节，无换行
  // body 不超过 64KB
}
```

### 6.2 响应头处理

```typescript
const contentType = runtimeAdapterRelayContentType(response.headers);
headers.set("content-type",
  contentType?.toLowerCase().startsWith("application/json")
    ? "application/json; charset=utf-8"
    : "text/plain; charset=utf-8"
);
headers.set("cache-control", "no-store");
```

**安全限制**：
- 仅透传 `content-type` 响应头
- 自动设置 `content-type` 默认值
- 禁止缓存（`no-store`）

### 6.3 无 body 响应处理

```typescript
const responseBody = [204, 205, 304].includes(response.status) ? null : (response.body ?? null);
```

204/205/304 状态码强制 body 为 null。

---

## 七、安全设计

### 7.1 身份绑定

```typescript
// Agent WebSocket attachment 必须与 storage 中的 identity 一致
if (attachment.owner !== identity.owner || attachment.org !== identity.org) {
  return { status: 503, message: "connected runtime adapter does not match its claimed identity" };
}
```

### 7.2 请求来源校验

```typescript
const identityMismatch = scope
  ? identity.owner !== scope.owner || identity.org !== scope.org
  : identity.owner !== requestOwner(request) || identity.org !== requestOrg(request, this.env);
```

支持两种模式：
- **有 scope**：与指定 scope 匹配（内部调用）
- **无 scope**：与请求携带的 owner/org 匹配（外部调用）

### 7.3 遗留 Org Key 处理

```typescript
const legacyIdentity = isLegacyOrgKey(identity.org);
if (!isCurrentOrgKey(identity.org) && (method !== "DELETE" || !legacyIdentity)) {
  return { status: 409, message: "runtime adapter identity must be reclaimed before use" };
}
```

DELETE 操作允许使用遗留 identity，其他操作必须使用当前 org key。

### 7.4 幂等性支持

```typescript
const idempotencyKey = request.headers.get("idempotency-key")?.trim();
if (idempotencyKey && idempotencyKey.length <= 128) {
  return { "idempotency-key": idempotencyKey };
}
```

透传 `idempotency-key` 响应头，支持客户端幂等重试。

---

## 八、可二次开发点

| 方向 | 说明 |
|------|------|
| **新增代理路径** | 修改 `runtimeAdapterProxyPath` 和 `runtimeAdapterRelayMethodAllowed` 添加新端点 |
| **自定义认证** | 替换 `runtimeAdapterServiceAuth` 中的 Bearer Token 为 OAuth/mTLS |
| **响应头扩展** | 当前仅透传 content-type，可扩展更多安全头 |
| **流式响应** | 当前 body 全量缓冲，可改为 chunked streaming |
| **多 Adapter 负载均衡** | 当前单 adapterID 单连接，可扩展为 adapter pool |
| **指标与监控** | pending 数量、超时率、backpressure 事件可导出为 metrics |

---

## 九、踩坑与限制

1. **WebSocket 帧大小限制**：`runtimeAdapterRelayFrameLimit = 512KB`，大响应需注意 JSON 转义膨胀
2. **桌面连接超时长**：最大 24h35s，长时任务需考虑 Coordinator 重启导致的连接丢失
3. **限流维度**：全局/Adapter/Owner 三级限流，DELETE 有预留配额，但正常 POST/GET 共享配额
4. **无重试机制**：请求超时或 Adapter 断开直接返回 503，客户端需自行重试
5. **Body UTF-8 硬性要求**：非 UTF-8 body 直接返回 400，不支持二进制流
