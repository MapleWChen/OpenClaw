---
title: Crabbox跨AZ容灾与区域调度策略深挖
summary: AWS多区域/多可用区容灾调度策略：区域候选优先级、AZ自动发现、Mac Host跨AZ分配、容量不足时的fallback机制
type: 方案
status: 有效
updated: 2026-08-30
---

# Crabbox 跨 AZ 容灾与区域调度策略深挖

## 1. 概述

Crabbox 的 AWS 调度器实现了**多层容灾策略**，从区域（Region）到可用区（AZ）再到具体资源（Mac Host/EC2 实例），每一层都有自动 fallback 机制。这是 Crabbox 高可用性的核心保障。

**调度层级**：
```
Region 层：awsRegionCandidates → 多区域候选列表
    ↓
AZ 层：awsAvailabilityZoneForRegion → AZ 发现与选择
    ↓
资源层：discoverMacHostID / allocateMacHost → 具体主机分配
    ↓
实例层：RunInstances → 实际启动（含竞态处理）
```

---

## 2. 区域调度策略（Region-level）

### 2.1 区域候选列表生成

`awsRegionCandidates` 函数构建**有序的区域候选列表**，按优先级排列：

```typescript
export function awsRegionCandidates(
  config,
  env,
  preferredRegion = "eu-west-1"
): string[] {
  if (config.awsPrivate) {
    return [requireAWSRegion(config.awsRegion, "awsRegion")];
  }
  if (config.target === "macos" && (config.hostID || config.awsMacHostID || config.awsAMI || config.awsSnapshot)) {
    return validAWSRegionCandidates([
      config.awsRegion || preferredRegion || env.CRABBOX_AWS_REGION || ""
    ]);
  }
  return validAWSRegionCandidates([
    preferredRegion,           // 1. 默认首选 eu-west-1
    config.awsRegion,          // 2. 请求级显式区域
    env.CRABBOX_AWS_REGION,    // 3. 环境变量全局区域
    ...env.CRABBOX_CAPACITY_REGIONS,  // 4. 环境变量容量区域列表
    ...config.capacityRegions  // 5. 请求级容量区域列表
  ]);
}
```

**优先级规则**：
1. **Private 模式**：仅使用 `config.awsRegion`（单区域锁定）
2. **Mac Host 固定模式**：若指定了 `hostID/awsMacHostID/awsAMI/awsSnapshot`，仅使用单个区域（避免跨区域资源不匹配）
3. **常规模式**：多区域候选，按上述顺序排列

### 2.2 区域验证

`validAWSRegionCandidates` 对候选列表进行清洗：

```typescript
function validAWSRegionCandidates(values: string[]): string[] {
  return uniqueStrings(values.map(sanitizeAWSRegion).filter(Boolean));
}
```

- `sanitizeAWSRegion`：验证区域名称格式（如 `eu-west-1`）
- `uniqueStrings`：去重，保持原始顺序
- 过滤无效/空字符串

### 2.3 环境变量控制

| 环境变量 | 用途 | 示例 |
|---------|------|------|
| `CRABBOX_AWS_REGION` | 全局默认区域 | `eu-west-1` |
| `CRABBOX_CAPACITY_REGIONS` | 额外容量区域（逗号分隔） | `us-east-1,ap-southeast-1` |

**请求级覆盖**：`config.capacityRegions` 和 `config.awsRegion` 优先级高于环境变量。

---

## 3. AZ 调度策略（AZ-level）

### 3.1 AZ 发现

`awsAvailabilityZoneForRegion` 为指定区域选择 AZ：

```typescript
export function awsAvailabilityZoneForRegion(
  config: Pick<LeaseConfig, "capacityAvailabilityZones">,
  env: Pick<Env, "CRABBOX_CAPACITY_AVAILABILITY_ZONES">,
  region: string
): string {
  return uniqueStrings([
    ...config.capacityAvailabilityZones,
    ...splitCommaList(env.CRABBOX_CAPACITY_AVAILABILITY_ZONES ?? "")
  ]).find((zone) => zone.startsWith(region)) ?? "";
}
```

**AZ 选择规则**：
1. 合并请求级 `capacityAvailabilityZones` 和环境变量 `CRABBOX_CAPACITY_AVAILABILITY_ZONES`
2. 去重
3. 返回第一个以目标 region 开头的 AZ
4. 若未找到，返回空字符串（让 AWS API 自动选择）

### 3.2 Mac Host 跨 AZ 分配

当没有指定 AZ 时，Mac Host 分配会**遍历所有 offerings**：

```typescript
if (!availabilityZone) {
  const offerings = await client.listMacHostOfferings(serverType);
  if (offerings.length === 0) {
    return json({ error: "no_mac_host_offerings", ... }, { status: 400 });
  }
  const failures: string[] = [];
  for (const offering of offerings) {
    try {
      const hosts = await client.allocateMacHost(
        serverType,
        offering.availabilityZone,
        `${clientToken}-${offering.availabilityZone.replaceAll("-", "")}`
      );
      return json({ hosts, availabilityZone: offering.availabilityZone, offerings }, { status: 201 });
    } catch (error) {
      failures.push(`${offering.availabilityZone}: ${error.message}`);
    }
  }
  return json({ error: "mac_host_allocation_failed", message: failures.join("; "), offerings }, { status: 502 });
}
```

**短路策略**：遇到第一个成功的 AZ 立即返回，不继续尝试。

**错误聚合**：所有 AZ 失败时，返回所有错误详情，便于诊断。

### 3.3 AZ 级竞态处理

在 `createServer` 中，macOS 实例启动有**双重 fallback**：

```typescript
// 第一次尝试：使用配置的 hostID
try {
  return await run(configuredMacHostID);
} catch (error) {
  // 如果是 Mac 且遇到 host 无效或容量不足
  if (isInvalidHostOrCapacityError(error)) {
    // 重新发现可用 host（可能在不同 AZ）
    const discovered = await this.discoverMacHostID(
      config.serverType,
      configuredMacHostID || lastMacHostID,  // 排除失败的 host
      macHostAvailabilityZone
    );
    return run(discovered);  // 第二次尝试
  }
  throw error;
}
```

**设计意图**：AWS Mac Host 分配可能出现竞态条件（host 状态在检查后被其他请求占用），通过自动重新发现提高成功率。

---

## 4. 容量感知调度

### 4.1 Quota 预检查

在 `createServer` 中，每个候选实例类型都会执行 `quotaPreflightAttempt`：

```typescript
for (const serverType of candidates) {
  const preflight = await this.quotaPreflightAttempt(
    serverType,
    config.capacityMarket,
    quotaCache
  );
  if (preflight) {
    attempts.push(preflight);
    failures.push(`${serverType}: ${preflight.message}`);
    if (config.capacityMarket === "spot") continue;
    // On-Demand 直接失败
    break;
  }
  // 尝试启动实例...
}
```

**作用**：提前发现配额不足，避免浪费启动时间。

### 4.2 容量市场（Capacity Market）

Crabbox 支持两种容量市场：

| 市场 | 说明 | Fallback 行为 |
|------|------|--------------|
| `spot` | Spot 实例 | 多个候选类型逐个尝试 |
| `on-demand` | 按需实例 | 首个配额不足即停止 |

---

## 5. 与 Tailscale 的容灾关系

### 5.1 网络层面的容灾

Crabbox 存在**三层网络暴露**：

| 层级 | 技术 | 容灾能力 |
|------|------|---------|
| 公网 IP | EC2 公网地址 | 基础暴露，依赖安全组 |
| Tailscale FQDN/IPv4 | Tailscale 内网 | 绕过公网，低延迟 |
| SSH-mesh (Pond) | 多跳转发 | 跨 provider 端点发现 |

**Tailscale 的角色**：当公网 IP 不可达时（安全组误配置、网络中断），SSH 客户端可通过 Tailscale 内网 IP（`100.x.x.x`）直接连接。

### 5.2 readyPoolLeaseSSHHost 多平面发现

```typescript
function readyPoolLeaseSSHHost(lease: LeaseRecord, requested: unknown): string {
  const host = nonSecretString(requested);
  const allowed = new Set([
    lease.host,                // 公网 IP
    lease.tailscale?.fqdn,     // Tailscale FQDN
    lease.tailscale?.ipv4      // Tailscale 内网 IP
  ]);
  return host && allowed.has(host) ? host : lease.host;
}
```

**策略**：优先使用请求的主机，若在允许集合内则返回；否则回退到公网 IP。

---

## 6. Mac Host 专属容灾策略

### 6.1 主机发现的三层过滤

`discoverMacHostID` 的过滤条件确保**只选择真正可用的主机**：

```typescript
Filter.1.Name = "instance-type" → serverType
Filter.2.Name = "state" → "available"
Filter.3.Name = "tag:crabbox" → "true"
// 可选：Filter.4.Name = "availability-zone" → 指定 AZ
```

**容量检查**：`awsMacHostHasLaunchCapacity` 验证：
- `availableInstanceCapacity` 中对应类型的 `availableCapacity > 0`
- 回退检查 `availableVCpus > 0`

### 6.2 保留租约重用

`retainedMacHostLease` 机制允许**已释放租约快速重用**同一台 Mac Host：

```typescript
// 查找条件
lease.state === "released"
lease.releaseDeletesServer !== false
lease.cloudID 存在
lease.owner/org 匹配
lease.provider === "aws" && lease.target === "macos"
leaseHostID(lease) === hostID
```

**优势**：
- 避免重新分配 Mac Host（Mac Host 分配可能很慢）
- 保持 SSH Key 连续性（`providerKey` 继承）
- 保持主机配置状态（已安装软件、网络配置）

### 6.3 管理员手动分配

`adminMacHostsRoute` 提供手动分配接口：

```
POST /admin/aws/mac-hosts
{
  "type": "mac2.metal",
  "availabilityZone": "eu-west-1a"
}
```

**用途**：当自动分配失败时，管理员可手动预分配主机，供后续租约使用。

---

## 7. 错误分类与处理策略

### 7.1 AWS 错误类型

| 错误 | 检测函数 | 处理策略 |
|------|---------|---------|
| `InvalidHostID.NotFound` | `isAWSInvalidHostIDError` | 重新发现新 host |
| `InsufficientCapacityOnHost` | `isAWSInsufficientCapacityOnHostError` | 重新发现新 host |
| `InvalidInstanceID.NotFound` | `isAWSInstanceNotFoundError` | 继续轮询（尚未创建） |
| `RunInstances: http 4xx` | 消息匹配 | 直接抛出（非私有模式） |
| `DryRunOperation` | 消息包含 | 正常返回 |

### 7.2 重试机制

Crabbox 采用**多层重试**：

1. **实例类型级**：多个候选类型（candidates）逐个尝试
2. **AZ 级**：Mac Host 分配遍历所有 AZ offerings
3. **Host 级**：`InvalidHostID` 后重新发现并重试
4. **区域级**：通过 `capacityRegions` 跨区域尝试

---

## 8. 关键代码路径索引

| 功能 | 文件 | 行号 |
|------|------|------|
| 区域候选生成 | `aws.ts` | 3153 |
| AZ 发现 | `aws.ts` | 3186 |
| Mac Host 跨 AZ 分配 | `fleet.ts` | 13126-13152 |
| Host 竞态处理 | `aws.ts` | 1989-1993 |
| Host 发现 | `aws.ts` | 2221 |
| Quota 预检查 | `aws.ts` | ~1600 |
| 保留租约重用 | `fleet.ts` | 15504 |
| SSH 主机多平面发现 | `fleet.ts` | 17370 |
| 管理员 Mac Host 接口 | `fleet.ts` | 13005 |

---

## 9. 设计亮点与可借鉴点

1. **多级 fallback 链**：区域 → AZ → 实例类型 → 具体主机，每级都有自动恢复
2. **短路策略**：Mac Host 分配遇到首个成功 AZ 立即返回，减少延迟
3. **错误聚合**：多 AZ 失败时返回所有错误详情，便于诊断
4. **容量感知**：Quota 预检查避免 wasteful 启动尝试
5. **保留重用**：`retainedMacHostLease` 避免重复分配稀缺的 Mac Host
6. **私网优先**：SSH 主机发现优先返回 Tailscale 内网地址

---

## 10. 待深挖方向

- [ ] Marketplace 路由计划如何与区域调度结合（weighted strategy 跨 region）
- [ ] Tailscale 与 Pond SSH-mesh 的深度集成细节
- [ ] macOS 实例的 Tailscale 支持路线图
- [ ] 与 Marketplace 的结算关联：跨 AZ 流量费用如何计入 quote
