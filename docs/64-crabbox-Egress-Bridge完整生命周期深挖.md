---
title: Crabbox Egress Bridge完整生命周期深挖
summary: Crabbox Egress Bridge的完整实现：Ticket机制、WebSocket双工通信、session状态机、替换检测、关闭清理的代码级分析
type: 方案
status: 有效
updated: 2026-08-30
---

# Crabbox Egress Bridge 完整生命周期深挖

## 1. 概述

Egress Bridge 是 Crabbox 实现**租约网络暴露**的另一种核心机制，与 Tailscale 互补。它通过 WebSocket 在租约的 host 端和 client 端之间建立**直接的双工通信通道**，支持：

- **Host 角色**：运行在租约内部的代理，监听本地服务端口
- **Client 角色**：外部访问端，通过 WebSocket 连接到 host
- **Session 管理**：基于 sessionID 的多路复用，支持并发多个连接
- **替换检测**：新 session 自动终止旧 session，防止资源泄漏
- **权限控制**：通过 `allow` 列表限制可访问的端口/服务

**核心设计原则**：
- **Ticket 驱动**：一次性凭证（120s TTL），消费即失效
- **WebSocket 全双工**：同一连接承载双向数据流
- **Session 幂等**：同一 sessionID 可重新激活，旧 session 自动清理
- **状态持久化**：active session 和 replaced session 分别存储，支持 Coordinator 重启恢复

---

## 2. Ticket 机制

### 2.1 Ticket 策略

```typescript
const ticketPolicies: Record<BridgeTicketKind, TicketPolicy> = {
  "webvnc-agent": {
    namespace: "webvnc-ticket:",
    tokenPrefix: "wvnc_",
    format: /^wvnc_[a-f0-9]{32}$/,
    ttlSeconds: 120,
  },
  "code-agent": {
    namespace: "code-ticket:",
    tokenPrefix: "code_",
    format: /^code_[a-f0-9]{32}$/,
    ttlSeconds: 120,
  },
  "egress-host": {
    namespace: "egress-ticket:",
    tokenPrefix: "egress_",
    format: /^egress_[a-f0-9]{32}$/,
    ttlSeconds: 120,
    role: "host",
  },
  "egress-client": {
    namespace: "egress-ticket:",
    tokenPrefix: "egress_",
    format: /^egress_[a-f0-9]{32}$/,
    ttlSeconds: 120,
    role: "client",
  },
};
```

**关键设计**：
- 所有 ticket 共享 120 秒 TTL
- `egress-host` 和 `egress-client` 共享同一命名空间 `egress-ticket:`
- 格式：`{prefix}_{32 hex chars}`，由 `crypto.getRandomValues` 生成

### 2.2 Ticket 创建流程

```
createEgressTicket(leaseID)
  ├─ 验证租约状态（必须 active）
  ├─ 验证请求者身份（bridgeTicketPrincipalForRequest）
  ├─ bridgeTickets.create("egress-host" | "egress-client", prepare)
  │   ├─ cleanupExpired(namespace)  // 清理过期 ticket
  │   ├─ prepare(now)  // 生成 ticket 内容
  │   │   ├─ 验证 sessionID（若提供）
  │   │   ├─ 检查 session 是否被替换（egressSessionWasReplaced）
  │   │   ├─ 生成/复用 sessionID
  │   │   └─ 返回 ticket input（不含 ticket/createdAt/expiresAt）
  │   ├─ 生成随机 ticket token
  │   ├─ 计算 expiresAt = now + 120s
  │   └─ 持久化到 storage
  ├─ activateEgressSession  // 激活 session
  └─ 返回 { ticket, leaseID, role, sessionID, expiresAt }
```

### 2.3 Ticket 消费流程

```
egressAgent(leaseID, role)
  ├─ 验证 WebSocket upgrade
  ├─ bridgeTickets.consumeAndUse(kind, ticket, identifier, use)
  │   ├─ withLock  // 确保串行化
  │   ├─ consumeUnderLock
  │   │   ├─ 验证 ticket 格式
  │   │   ├─ 读取 ticket 记录
  │   │   ├─ 检查过期
  │   │   ├─ 验证 role 匹配
  │   │   ├─ 验证租约归属
  │   │   ├─ 检查当前 ticket 有效性
  │   │   └─ 删除 ticket（一次性）
  │   └─ use(consumed)
  │       ├─ 检查 session 是否被替换
  │       ├─ 检查租约状态（必须 active）
  │       ├─ 创建 WebSocket upgrade
  │       ├─ 构造 BridgeAttachment
  │       ├─ activateEgressSession
  │       ├─ 注册 socket 到 egressHosts/egressClients
  │       └─ acceptBridgeWebSocket
```

---

## 3. Session 状态机

### 3.1 状态定义

```
EgressSessionStatus {
  leaseID: string;
  sessionID: string;
  allow: string[];        // 允许访问的端口/服务
  profile?: string;       // 可选 profile 标识
  createdAt: string;
  updatedAt: string;
}
```

**存储位置**：
- Active session：`egress-session:{leaseID}`（Durable Object storage）
- Replaced sessions：`egress-replaced:{leaseID}`（数组，最多保留 N 个）
- 内存缓存：`egressSessions: Map<leaseID, EgressSessionStatus>`
- 替换记录：`replacedEgressSessions: Map<leaseID, string[]>`

### 3.2 激活逻辑

```typescript
private async activateEgressSession(
  leaseID, sessionID, profile, allow, nowDate
): Promise<void> {
  const previous = this.egressSessions.get(leaseID);
  
  // 检查 session 是否已被替换
  if (this.egressSessionWasReplaced(leaseID, sessionID)) return;
  
  // 检查是否需要激活（新 session 或同一 session 重新激活）
  if (!shouldActivateEgressSession(previous, sessionID, nowDate.toISOString())) return;
  
  // 如果存在旧 session 且 sessionID 不同，记录 replaced 并清理
  if (previous && previous.sessionID !== sessionID) {
    await this.recordReplacedEgressSession(leaseID, previous.sessionID);
    await this.clearEgressSession(leaseID, previous.sessionID, 1012, "replaced by a newer egress session");
  }
  
  // 创建/更新 session 状态
  const sessionStatus: EgressSessionStatus = {
    leaseID,
    sessionID,
    allow: allow.length > 0 ? allow : (previous?.allow ?? []),
    createdAt: previous?.sessionID === sessionID ? previous.createdAt : now,
    updatedAt: now,
    ...(profile ? { profile } : {}),
  };
  
  // 持久化 + 内存缓存
  await this.state.storage.put(activeEgressSessionKey(leaseID), sessionStatus);
  this.egressSessions.set(leaseID, sessionStatus);
}
```

**关键规则**：
- 同一 sessionID 重新激活时，保留 `createdAt`（幂等）
- 不同 sessionID 激活时，旧 session 被标记为 replaced 并清理
- `allow` 列表：新请求的 allow 优先，回退到 previous allow

### 3.3 替换检测

```typescript
private egressSessionWasReplaced(leaseID: string, sessionID: string): boolean {
  return this.replacedEgressSessions.get(leaseID)?.includes(sessionID) ?? false;
}
```

**实现**：内存 Set 存储已替换的 sessionID 列表，最多保留 `replacedEgressSessionsPerLease` 个。

### 3.4 状态持久化与恢复

```typescript
private async hydrateEgressSessionState(leaseID: string): Promise<void> {
  if (this.hydratedEgressSessionState.has(leaseID)) return;
  
  const pending = (async () => {
    const [storedActive, storedReplaced] = await Promise.all([
      this.state.storage.get<EgressSessionStatus>(activeEgressSessionKey(leaseID)),
      this.state.storage.get<string[]>(replacedEgressSessionsKey(leaseID)),
    ]);
    
    // 恢复 replaced sessions
    const replaced = boundedReplacedEgressSessions(storedReplaced);
    if (replaced.length > 0) {
      this.replacedEgressSessions.set(leaseID, replaced);
    }
    
    // 恢复 active session（若未被 replaced）
    const active = storedEgressSessionStatus(storedActive, leaseID);
    if (active && !replaced.includes(active.sessionID)) {
      this.egressSessions.set(leaseID, active);
    }
    
    this.hydratedEgressSessionState.add(leaseID);
  })();
  
  this.egressSessionStateHydrations.set(leaseID, pending);
  try {
    await pending;
  } finally {
    if (this.egressSessionStateHydrations.get(leaseID) === pending) {
      this.egressSessionStateHydrations.delete(leaseID);
    }
  }
}
```

**设计**：单次 hydration 保证，使用 Promise 去重，避免并发恢复冲突。

---

## 4. WebSocket 连接管理

### 4.1 连接注册

```typescript
const key = egressSocketKey(leaseID, sessionID);
if (role === "host") {
  closeSocket(this.egressHosts.get(key), 1012, "replaced by a newer egress host");
  this.egressHosts.set(key, agent);
} else {
  closeSocket(this.egressClients.get(key), 1012, "replaced by a newer egress client");
  this.egressClients.set(key, agent);
}
this.acceptBridgeWebSocket(agent, attachment);
```

**关键行为**：
- 同一 `(leaseID, sessionID)` 的已有连接会被**优雅关闭**（code 1012 = service restart）
- 新连接注册到 `egressHosts` 或 `egressClients` Map
- `acceptBridgeWebSocket` 注册消息/关闭/错误处理器

### 4.2 连接关闭

```typescript
private async clearEgressSession(
  leaseID: string, sessionID: string, code: number, reason: string
): Promise<void> {
  const key = egressSocketKey(leaseID, sessionID);
  closeSocket(this.egressHosts.get(key), code, reason);
  closeSocket(this.egressClients.get(key), code, reason);
  this.egressHosts.delete(key);
  this.egressClients.delete(key);
  
  // 清理 active session（仅当匹配当前 sessionID）
  const clearedActiveSession = this.egressSessions.get(leaseID)?.sessionID === sessionID;
  if (clearedActiveSession) {
    await this.recordReplacedEgressSession(leaseID, sessionID);
    this.egressSessions.delete(leaseID);
    await this.state.storage.delete(activeEgressSessionKey(leaseID));
  }
}
```

**清理范围**：
- 关闭 host 和 client 两端 WebSocket
- 从内存 Map 删除
- 若为 active session，记录到 replaced 并删除持久化记录

### 4.3 状态查询

```typescript
private async egressStatus(request: Request, identifier: string): Promise<Response> {
  const lease = await this.resolveLease(identifier, request, false);
  await this.hydrateEgressSessionState(lease.id);
  const session = this.egressSessions.get(lease.id);
  const key = session ? egressSocketKey(lease.id, session.sessionID) : undefined;
  const host = key ? this.egressHosts.get(key) : undefined;
  const client = key ? this.egressClients.get(key) : undefined;
  
  return json({
    leaseID: lease.id,
    slug: lease.slug,
    active: session !== undefined,
    sessionID: canManage ? (session?.sessionID ?? "") : "",
    profile: canManage ? (session?.profile ?? "") : "",
    allow: canManage ? (session?.allow ?? []) : [],
    hostConnected: host?.readyState === WebSocket.OPEN,
    clientConnected: client?.readyState === WebSocket.OPEN,
    createdAt: canManage ? (session?.createdAt ?? "") : "",
  });
}
```

---

## 5. 生命周期时序

### 5.1 正常流程

```
T+0s     Client 创建 ticket
       → createEgressTicket
         ├─ 验证租约 active
         ├─ 生成 ticket (egress_xxx, TTL=120s)
         ├─ activateEgressSession
         │   └─ session 状态持久化
         └─ 返回 { ticket, sessionID }

T+1s     Host 连接
       → egressAgent(role="host")
         ├─ 消费 ticket（一次性）
         ├─ 创建 WebSocket
         └─ 注册到 egressHosts

T+2s     Client 连接
       → egressAgent(role="client")
         ├─ 消费 ticket（一次性，此时 ticket 应已被 host 消费？需验证）
         ├─ 创建 WebSocket
         └─ 注册到 egressClients

T+3s     双向通信建立
       → host ↔ client 通过 WebSocket 交换数据
       → Coordinator 负责转发/桥接

T+120s   Ticket 过期
       → 新连接无法建立
       → 已有连接继续（ticket 仅用于握手）

T+∞      Session 终止
       → clearEgressSession
         ├─ 关闭两端 WebSocket
         ├─ 清理内存
         └─ 清理持久化
```

### 5.2 Session 替换流程

```
T+0s     Session A 激活
       → egressSessions[leaseID] = { sessionID: "A", ... }

T+1s     Session B 创建（同一 leaseID）
       → createEgressTicket
         └─ activateEgressSession
           ├─ 检测到 previous.sessionID !== "B"
           ├─ recordReplacedEgressSession(leaseID, "A")
           ├─ clearEgressSession(leaseID, "A", 1012, "replaced")
           └─ egressSessions[leaseID] = { sessionID: "B", ... }

T+2s     Session A 的 WebSocket 收到 close(1012)
       → 客户端应重连或使用新 session
```

### 5.3 Coordinator 重启恢复

```
Coordinator 重启
  → 内存状态清空（egressSessions, egressHosts, egressClients）
  → 已有 WebSocket 连接断开（Durable Object 状态不保留 socket）
  
客户端重连
  → egressStatus 返回 active: false
  → 客户端需创建新 ticket
  → 新 session 激活，旧 replaced sessions 记录仍存在于 storage
```

**关键**：Durable Object 的 storage 持久化 active session 和 replaced sessions，但 WebSocket 连接本身不持久化。重启后所有连接断开，需客户端重新发起。

---

## 6. 与 Tailscale 的对比

| 特性 | Egress Bridge | Tailscale |
|------|--------------|-----------|
| **网络模型** | WebSocket 中继（Coordinator 转发） | 直接内网（100.x.x.x） |
| **连接建立** | Ticket + WebSocket upgrade | Auth Key + tailscale up |
| **生命周期** | 120s ticket + 持久化 session | 10min ephemeral key + 实例生命周期 |
| **多路复用** | sessionID 多路 | 每个设备独立 |
| **替换策略** | 新 session 替换旧 session | 无内置替换（依赖 key 过期） |
| **状态持久化** | Active + Replaced 双状态 | tailscaled.state 文件 |
| **适用场景** | 临时端口转发、VNC/代码执行 | 持久网络暴露、SSH |
| **平台限制** | 理论上平台无关 | 仅 Linux |

**互补关系**：
- Egress Bridge 适合**短生命周期的临时端口转发**（如 WebVNC、代码执行）
- Tailscale 适合**长生命周期的网络暴露**（如 SSH、服务访问）
- 两者可同时启用，通过 `readyPoolLeaseSSHHost` 统一发现

---

## 7. 安全模型

### 7.1 Ticket 安全

| 属性 | 值 | 说明 |
|------|---|------|
| TTL | 120s | 短生命周期，降低泄露风险 |
| 格式 | 32 hex chars | 128-bit 熵，防暴力破解 |
| 消费模式 | 一次性 | 消费后立即删除 |
| 命名空间隔离 | egress-ticket: | 与其他 ticket 类型隔离 |

### 7.2 权限边界

```typescript
const principal = await this.bridgeTicketPrincipalForRequest(request);
```

**Principal 来源**：
- Admin token
- Shared token
- Portal session
- GitHub grant

**验证链**：
1. `bridgeTicketPrincipalForRequest` 提取请求身份
2. `bridgeTicketLeaseForRequest` 验证身份与租约归属
3. `leaseManageableByRequest` 检查管理权限

### 7.3 租约状态检查

```typescript
if (lease.state !== "active") {
  return json({ error: "egress_unavailable", message: "lease is not active" }, { status: 409 });
}
```

**约束**：只有 `active` 状态的租约才能建立 Egress Bridge。

### 7.4 Allow 列表

```typescript
allow: boundedEgressAllowlist(input.allow)
```

**用途**：限制 host 端可暴露的端口/服务范围，防止越权访问。

---

## 8. 关键代码路径索引

| 功能 | 文件 | 行号 |
|------|------|------|
| Ticket 策略定义 | `bridge-tickets.ts` | ~60 |
| Ticket 创建 | `bridge-tickets.ts` | ~120 |
| Ticket 消费 | `bridge-tickets.ts` | ~160 |
| Egress ticket 创建 | `fleet.ts` | 8942 |
| Egress agent | `fleet.ts` | 9009 |
| Session 激活 | `fleet.ts` | 2380 |
| 替换检测 | `fleet.ts` | 2421 |
| Replaced 记录 | `fleet.ts` | 2427 |
| 状态持久化恢复 | `fleet.ts` | 2438 |
| Session 清理 | `fleet.ts` | 11346 |
| 状态查询 | `fleet.ts` | 9081 |

---

## 9. 设计亮点与可借鉴点

1. **Ticket + WebSocket 双因子**：短期 ticket 用于身份验证，WebSocket 用于数据传输，职责分离
2. **Session 幂等激活**：同一 sessionID 可重新激活，适合网络闪断恢复
3. **替换链追踪**：`replacedEgressSessions` 记录历史 session，支持审计和调试
4. **内存+持久化双层缓存**：hydration 机制确保 Coordinator 重启后状态一致
5. **优雅关闭**：code 1012（service restart）告知客户端即将重新连接
6. **双角色统一接口**：host 和 client 共享同一套 ticket/WebSocket 基础设施

---

## 10. 待深挖方向

- [ ] WebVNC 和 code-agent 的完整实现（同属 BridgeTicket 体系）
- [ ] Tailscale 与 Pond SSH-mesh 的深度集成细节
- [ ] macOS 实例的 Tailscale 支持路线图
- [ ] Runtime Adapter Relay 的完整协议设计
- [ ] 与 Marketplace 的结算关联：Egress 数据流量如何计入 quote
