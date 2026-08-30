---
title: whatsapp 渠道适配器精读
summary: WhatsApp 扩展模块精读：accounts 多账号管理、auth-store 凭据存储、inbound socket session、durable-receive 持久接收、action-runtime reaction 发送、send-api 出站消息发送
status: 有效
type: 报告
updated: 2026-08-29
---

# whatsapp 渠道适配器精读

## 概览

`extensions/whatsapp/` 是 OpenClaw 的 WhatsApp 渠道适配器，约 120+ 文件、3.5 万行 TypeScript。它基于 Baileys（WhatsApp Web 协议库）实现，支持多账号、group/dm 策略、reaction、media 处理、outbound mentions 等。

### 文件规模

| 目录 | 行数 | 职责 |
|------|------|------|
| `src/inbound/` | ~8,000 | 入站消息处理（socket、extract、send、access-control） |
| `src/accounts.ts` | 172 | 账号管理 |
| `src/action-runtime.ts` | 77 | Agent action 运行时（reaction） |
| `src/auth-store.ts` | ~300 | 凭据存储与读取 |
| `src/approval-native.ts` | ~100 | 原生 approval 流程 |

## accounts 多账号管理

### 核心类型

```typescript
export type ResolvedWhatsAppAccount = {
  accountId: string;
  name?: string;
  enabled: boolean;
  sendReadReceipts: boolean;
  messagePrefix?: string;
  defaultTo?: string;
  authDir: string;
  isLegacyAuthDir: boolean;
  selfChatMode?: boolean;
  allowFrom?: string[];
  groupAllowFrom?: string[];
  groupPolicy?: GroupPolicy;
  mentionPatterns?: WhatsAppAccountConfig["mentionPatterns"];
  dmPolicy?: DmPolicy;
  historyLimit?: number;
  textChunkLimit?: number;
  streaming?: WhatsAppAccountConfig["streaming"];
  mediaMaxMb?: number;
  ackReaction?: WhatsAppAccountConfig["ackReaction"];
  reactionLevel?: WhatsAppAccountConfig["reactionLevel"];
  groups?: WhatsAppAccountConfig["groups"];
  direct?: WhatsAppAccountConfig["direct"];
  replyToMode?: ReplyToMode;
};
```

### 默认媒体大小限制

```typescript
export const DEFAULT_WHATSAPP_MEDIA_MAX_MB = 50;
```

### Auth 目录解析

```typescript
export function listWhatsAppAuthDirs(cfg: OpenClawConfig): string[] {
  const oauthDir = resolveOAuthDir();
  const whatsappDir = path.join(oauthDir, "whatsapp");
  const authDirs = new Set<string>([oauthDir, path.join(whatsappDir, DEFAULT_ACCOUNT_ID)]);
  
  const accountIds = listConfiguredAccountIds(cfg);
  for (const accountId of accountIds) {
    authDirs.add(resolveWhatsAppAuthDir({ cfg, accountId }).authDir);
  }
  
  try {
    const entries = fs.readdirSync(whatsappDir, { withFileTypes: true });
    for (const entry of entries) {
      if (!entry.isDirectory()) continue;
      authDirs.add(path.join(whatsappDir, entry.name));
    }
  } catch { /* ignore missing dir */ }
  
  return Array.from(authDirs);
}
```

**设计要点**：
- 扫描 `~/.config/openclaw/oauth/whatsapp/` 目录下所有子目录作为 auth 候选
- 支持 legacy auth（Baileys 凭据直接放在 oauth 根目录）
- `hasAnyWhatsAppAuth()` 检查是否存在可用凭据

## auth-store 凭据存储

WhatsApp 使用基于文件的凭据存储（Baileys 格式），包含：
- `creds.json`：认证凭据（配对信息、密钥）
- `private_key`：私钥文件
- `lid-mapping-{phone-digits}.json`：PN ↔ LID 映射

### 认证状态

```typescript
export function resolveWhatsAppAuthDir(params: { cfg: OpenClawConfig; accountId: string }): {
  authDir: string;
  isLegacy: boolean;
}
```

支持两种 auth 模式：
1. **Legacy**：凭据直接放在 `~/.config/openclaw/oauth/`
2. **Modern**：凭据放在 `~/.config/openclaw/oauth/whatsapp/{accountId}/`

## inbound socket session

`inbound/socket-session.ts`（491 行）管理单个 WhatsApp 连接的 inbound socket。

### 核心职责

- 监听 Baileys WASocket 事件（messages、connection-update、presence-update）
- 消息去重（`baileys-cache.ts`、`dedupe.ts`）
- 消息提取与规范化（`extract.ts`）
- 发送回执（read receipt、delivery）
- 重连策略（`reconnect.ts`）

### 连接状态管理

```typescript
const RECONNECT_IN_PROGRESS_ERROR = "no active socket - reconnection in progress";
const BAILEYS_MESSAGE_TTL_MS = 10 * 60 * 1000;  // 10 分钟
```

### Reachout Timelock

```typescript
function formatReachoutTimelockError(state: ReachoutTimelockState): string {
  const details = [
    state.enforcementType ? `type=${state.enforcementType}` : undefined,
    state.timeEnforcementEnds instanceof Date && Number.isFinite(state.timeEnforcementEnds.getTime())
      ? `until=${state.timeEnforcementEnds.toISOString()}` : undefined,
  ].filter(Boolean);
  return `WhatsApp reachout timelock is active; direct messages are temporarily blocked${details.length ? ` (${details.join(", ")})` : ""}`;
}
```

**设计要点**：
- Reachout Timelock 防止机器人主动打扰用户
- 基于时间的自动解除机制

## durable-receive 持久接收

`inbound/durable-receive.ts`（158 行）实现消息的持久化接收确认。

### 设计要点

- 通过 durable delivery 机制确保消息不丢失
- 支持 `DurableDelivery` 语义：即使处理失败，消息仍保留在队列中

## inbound/extract 消息提取

`inbound/extract.ts`（501 行）负责从 Baileys 的 proto 消息中提取内容。

### 消息投影链

```typescript
export function projectWhatsAppInboundMessage(message: proto.IMessage | undefined): proto.IMessage[] {
  const chain: proto.IMessage[] = [];
  let current = normalizeMessageContent(message);
  while (current && chain.length < 4) {
    chain.push(current);
    current = getFutureProofInnerMessage(current);
  }
  return chain;
}
```

**设计要点**：
- WhatsApp 消息可能存在嵌套（如 forwarded 消息包含 inner message）
- 最多展开 4 层，防止无限递归
- `getFutureProofInnerMessage()` 向前兼容未来协议版本

### 媒体处理

```typescript
function resolveInboundMediaMimetype(params: { mediaType?: string; mimeType?: string }): string {
  // 优先使用 mediaType，fallback 到 mimeType
  // 支持 image/*、video/*、audio/*、application/*
}
```

## inbound/access-control 访问控制

`inbound/access-control.ts`（207 行）实现入站消息的访问控制。

### 策略

```typescript
type BlockedInboundAccessControlResult = {
  allowed: false;
  shouldMarkRead: false;
  isSelfChat: boolean;
  resolvedAccountId: string;
};

type AcceptedInboundAccessControlResult = {
  allowed: true;
  shouldMarkRead: true;
  isSelfChat: boolean;
  resolvedAccountId: string;
  admission: WhatsAppInboundAdmission;
};
```

### Group Policy

- **"open"**：groups bypass allowFrom，只有 mention-gating
- **"disabled"**：block all group messages
- **"allowlist"**：只允许 groupAllowFrom/allowFrom 中的发送者

### Pairing Grace

```typescript
const PAIRING_REPLY_HISTORY_GRACE_MS = 30_000;
```

连接后 30 秒内的消息自动通过 pairing 检查（用于配对确认流程）。

## action-runtime reaction 发送

`action-runtime.ts`（77 行）实现 WhatsApp 的 reaction 功能。

```typescript
export async function handleWhatsAppAction(params: Record<string, unknown>, cfg: OpenClawConfig): Promise<AgentToolResult<unknown>> {
  const action = readStringParam(params, "action", { required: true });
  
  if (action === "react") {
    const accountId = readStringParam(params, "accountId");
    if (!whatsAppConfig) throw new Error("WhatsApp reactions are disabled.");
    if (!isActionEnabled("reactions")) throw new Error("WhatsApp reactions are disabled.");
    
    const reactionLevelInfo = resolveWhatsAppReactionLevel({ cfg, accountId: accountId ?? undefined });
    if (!reactionLevelInfo.agentReactionsEnabled) {
      throw new Error(`WhatsApp agent reactions disabled (reactionLevel="${reactionLevelInfo.level}"). ` +
        `Set channels.whatsapp.reactionLevel to "minimal" or "extensive" to enable.`);
    }
    
    const chatJid = readStringParam(params, "chatJid", { required: true });
    const messageId = readStringParam(params, "messageId", { required: true });
    const { emoji, remove, isEmpty } = readReactionParams(params, { ... });
    
    const resolved = whatsAppActionRuntime.resolveAuthorizedWhatsAppOutboundTarget({
      cfg, chatJid, accountId, actionLabel: "reaction",
    });
    
    await whatsAppActionRuntime.sendReactionWhatsApp(resolved.to, messageId, resolvedEmoji, { ... });
    // ...
  }
}
```

**设计要点**：
- reaction 通过 `action-runtime` 暴露给 Agent 作为 tool
- `reactionLevel` 控制 reaction 粒度（"minimal" / "extensive"）
- 需要先通过 `resolveAuthorizedWhatsAppOutboundTarget()` 验证权限

## send-api 出站消息发送

`inbound/send-api.ts`（303 行）实现 WhatsApp 出站消息发送的完整 API。

### 消息类型支持

- 文本消息
- 结构化联系人（vcard）
- 结构化位置
- 贴纸（sticker）
- 图片/视频/音频/文档

### LID 映射

```typescript
export function createWebSendApi(params: {
  sock: { sendMessage; sendPresenceUpdate };
  defaultAccountId: string;
  resolveOutboundMentions?: (params: { jid: string; text: string }) => Promise<WhatsAppOutboundMentionResolution>;
  authDir?: string;  // 用于 LID 映射
}) {
  const resolveOutboundJid = (recipient: string): string =>
    params.authDir
      ? toWhatsappJidWithLid(recipient, { authDir: params.authDir })
      : toWhatsappJid(recipient);
}
```

**设计要点**：
- 支持 PN（Phone Number）和 LID（Linked ID）两种地址格式
- 通过 `lid-mapping-{phone-digits}.json` 文件自动映射

## 可二次开发性

**高**。WhatsApp 扩展模块基于 Baileys 构建，架构清晰：

### 扩展点
1. **新增消息类型**：在 `inbound/send-api.ts` 添加新的 `WhatsAppSendKind`
2. **自定义 reaction**：修改 `action-runtime.ts` 添加新的 action
3. **媒体处理**：在 `inbound/media.ts` 添加新的媒体类型处理
4. **访问控制**：在 `inbound/access-control.ts` 添加新的策略
5. **Outbound mentions**：在 `inbound/outbound-mentions.ts` 自定义 mention 解析

### 限制
- 依赖 Baileys 协议，WhatsApp Web 协议变更可能破坏兼容性
- 多账号路由逻辑在 `accounts.ts`，改动需考虑所有调用点
- 消息提取（`extract.ts`）依赖 Baileys proto 定义，版本升级需同步
