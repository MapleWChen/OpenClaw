---
title: nodes 设备清单与 exec 审批精读
summary: Nodes 设备管理模块精读：device inventory 合并策略、device pairing/token 管理、exec approvals 文件/原生双轨、approval allowlist 模式匹配
status: 有效
type: 报告
updated: 2026-08-29
---

# nodes 设备清单与 exec 审批精读

## 概览

`ui/src/lib/nodes/` 是 OpenClaw 的设备/节点管理模块，约 4 个文件、1025 行 TypeScript。它提供统一的设备清单（合并 paired devices 和 node catalog）、exec 审批管理（文件 allowlist + 原生规则双轨）。

## 设备清单

### 合并策略

`inventory.ts` 将两种数据源合并：

```typescript
export function buildDeviceInventory(params: {
  paired: PairedDevice[];
  nodes: Array<Record<string, unknown>>;
  presence?: PresenceEntry[];
}): DeviceInventoryGroup[] {
  // 1. 解析 node list entries
  // 2. 解析 presence entries
  // 3. 合并 devices 和 nodes
  // 4. 按 groupKey 分组
  // 5. 排序（connected > recency > id）
}
```

### 分组键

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
- 优先按 display name 分组
- Fallback 到 client id + client mode
- 最后 fallback 到 device id（永不合并）

### 陈旧条目清理

```typescript
export function listStaleInventoryEntries(groups: DeviceInventoryGroup[]): DeviceInventoryEntry[] {
  return groups.flatMap((group) =>
    group.duplicates.filter(
      (entry) =>
        !entry.connected &&
        (entry.autoApproved ||
          (entry.device !== undefined && entry.device.approvedVia === undefined)),
    ),
  );
}
```

**可安全清理的陈旧条目**：
- 当前离线
- 且是 auto-approved（silent / trusted-CIDR / SSH-verified）
- 或是 pre-provenance 设备（无 approval 记录）

## Device Pairing 与 Token

### PairedDevice

```typescript
export type PairedDevice = {
  deviceId: string;
  publicKey?: string;
  displayName?: string;
  operatorLabel?: string;
  platform?: string;
  clientId?: string;
  clientMode?: string;
  role?: string;
  roles?: string[];
  scopes?: string[];
  remoteIp?: string;
  tokens?: DeviceTokenSummary[];
  approvedVia?: "owner" | "silent" | "trusted-cidr" | "ssh-verified" | "bootstrap";
  connected?: boolean;
  createdAtMs?: number;
  approvedAtMs?: number;
  lastSeenAtMs?: number;
};
```

### DeviceTokenSummary

```typescript
export type DeviceTokenSummary = {
  role: string;
  scopes?: string[];
  createdAtMs?: number;
  rotatedAtMs?: number;
  revokedAtMs?: number;
  lastUsedAtMs?: number;
};
```

## Exec 审批双轨

### 文件 allowlist

```typescript
export type ExecApprovalsFile = {
  version?: number;
  socket?: { path?: string };
  defaults?: ExecApprovalsDefaults;
  agents?: Record<string, ExecApprovalsAgent>;
};
```

### 原生规则

```typescript
export type NativeExecApprovalsSnapshot =
  | {
      enabled: true;
      hash: string;
      baseHash?: string;
      defaultAction: "allow" | "deny" | "prompt";
      rules: NativeExecApprovalRule[];
      constraints?: Record<string, boolean>;
    }
  | { enabled: false; message?: string };

export type NativeExecApprovalRule = {
  pattern: string;
  action: "allow" | "deny" | "prompt";
  shells?: string[];
  description?: string;
  enabled?: boolean;
};
```

### 默认策略

```typescript
type ExecApprovalsDefaults = {
  security?: ExecSecurity;    // "deny" | "allowlist" | "full"
  ask?: ExecAsk;              // "off" | "on-miss" | "always"
  askFallback?: ExecSecurity;
  autoAllowSkills?: boolean;
};
```

**设计要点**：
- `security` 控制默认安全级别
- `ask` 控制何时询问用户
- `askFallback` 询问失败时的 fallback
- `autoAllowSkills` 允许 skill 自动执行

## Exec Approvals Allowlist

```typescript
export type ExecApprovalsAllowlistEntry = {
  id?: string;
  pattern: string;           // 命令模式（支持 glob）
  source?: "allow-always";
  commandText?: string;      // 原始命令文本
  argPattern?: string;       // 参数模式（ECMAScript regex）
  lastUsedAt?: number;
  lastUsedCommand?: string;
  lastResolvedPath?: string;
};
```

**设计要点**：
- `pattern` 匹配命令名（非完整路径）
- `argPattern` 使用 ECMAScript 正则匹配参数
- `lastResolvedPath` 记录命令实际路径（用于审计）

## 可二次开发性

**中**。Nodes 模块是基础设施：

### 扩展点
1. **新增设备角色**：在 `deviceRoles()` 添加新角色
2. **自定义 approval 规则**：扩展 `NativeExecApprovalRule`
3. **自动清理策略**：修改 `listStaleInventoryEntries()`

### 限制
- 设备 pairing 逻辑在 Gateway 服务端，前端仅展示
- Exec approval 双轨设计是硬编码的，新增轨需修改核心逻辑
- Token 管理涉及加密操作，前端不直接处理
