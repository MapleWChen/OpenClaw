---
title: Crabbox Mac Host分配策略深挖
summary: AWS Mac Dedicated Host自动发现、保留策略、配额管理与管理员接口的完整实现分析
type: 方案
status: 有效
updated: 2026-08-30
---

# Crabbox Mac Host 分配策略深挖

## 1. 概述

Crabbox 对 AWS Mac Dedicated Host 提供了完整的生命周期管理能力，覆盖从主机发现、分配、租约绑定、保留重用直到释放的完整闭环。这是 Crabbox 云沙箱后端中最复杂的资源调度子系统之一，专门解决 macOS 构建/测试场景对专用物理硬件的刚性需求。

**核心设计目标**：
- 自动化 Mac Host 发现与分配，避免人工干预
- 租约级资源保留（reuse released host），降低分配延迟与成本
- 配额感知的弹性调度，防止超出 AWS 服务配额
- 管理员可观测接口，支持手动介入与审计

---

## 2. 支持的主机类型

Crabbox 通过 `awsMacHostQuotaSpecs` 映射表管理所有受支持的 Mac 实例类型：

| 实例类型 | Quota Code | 说明 |
|----------|-----------|------|
| mac1 | L-A8448DC5 | 第一代 Mac |
| mac2 | L-5D8DADF5 | 第二代 Mac |
| mac2-m1ultra | L-AE4D744C | M1 Ultra |
| mac2-m2 | L-B90B5B66 | M2 |
| mac2-m2pro | L-14F120D1 | M2 Pro |
| mac-m3ultra | L-7108A7B5 | M3 Ultra |
| mac-m4 | L-2CBA8B92 | M4 |
| mac-m4max | L-D82CB68A | M4 Max |
| mac-m4pro | L-6919FC30 | M4 Pro |

**关键约束**：所有 Mac Host 必须满足 `instanceType.startsWith("mac") && instanceType.endsWith(".metal")` 过滤条件。

---

## 3. 主机发现与分配流程

### 3.1 自动发现（discoverMacHostID）

`discoverMacHostID` 是 Crabbox 的 Mac Host 发现引擎，采用三层过滤策略：

```typescript
// 过滤条件
Filter.1.Name = "instance-type" → serverType
Filter.2.Name = "state" → "available"
Filter.3.Name = "tag:crabbox" → "true"
// 可选：Filter.4.Name = "availability-zone" → 指定 AZ
```

**发现逻辑**：
1. 调用 `DescribeHosts` 获取所有可用且带 `crabbox=true` 标签的 Mac Host
2. 通过 `awsMacHostIDFromDescribeHosts` 筛选：
   - 排除 `excludedHostID`（上次失败的 host）
   - 状态必须为 `available`
   - 必须有足够的 `availableCapacity` 对应 `serverType`
3. 返回第一个匹配的 `hostID`

**容量检查**（`awsMacHostHasLaunchCapacity`）：
- 优先检查 `availableInstanceCapacity` 中对应 `instanceType` 的 `availableCapacity > 0`
- 回退检查 `availableVCpus > 0`（兼容旧版 API 响应格式）

**错误处理**：若未找到可用主机，抛出明确错误提示，建议手动分配 host 或设置 `CRABBOX_HOST_ID`。

### 3.2 AZ 决策（macHostAvailabilityZoneForLaunch）

AZ 选择遵循以下优先级：
1. **子网优先**：若配置了 `subnetID`，从子网描述中获取 AZ
2. **环境变量**：`CRABBOX_AWS_REGION` 或默认 `eu-west-1`
3. **AWS 可用区查询**：`awsAvailabilityZoneForRegion` 动态探测

### 3.3 主动分配（allocateMacHost）

当没有现成可用主机时，Crabbox 会主动创建：

```typescript
// 分配参数
AutoPlacement: "off"                    // 禁用自动放置，确保独占
ClientToken: 自定义 token               // 幂等性保证
InstanceType: serverType
Quantity: "1"
TagSpecification:
  - ResourceType: "dedicated-host"
    Tags: { crabbox: "true", created_by: "crabbox" }
```

**分配后验证**：
1. 先通过 `AllocateHosts` 获取 `hostIDSet`
2. 构造 fallback 主机对象（防止 API 失败）
3. 调用 `DescribeHosts` 验证主机状态
4. 返回验证后的主机列表或 fallback

### 3.4 干跑验证（dryRunAllocateMacHost）

支持 `DryRun: "true"` 模式，用于：
- 预检配额是否足够
- 验证 AZ 是否有可用容量
- 不实际扣费，返回 `DryRunOperation` 或错误详情

---

## 4. 租约级主机保留策略

### 4.1 retainedMacHostLease 机制

这是 Crabbox Mac Host 调度的核心优化，避免每次创建租约都重新分配主机：

```typescript
// 查找条件（严格匹配）
lease.state === "released"                      // 已释放
lease.releaseDeletesServer !== false            // 未标记删除服务器
lease.cloudID 存在                              // 有云资源 ID
lease.owner/org 匹配                            // 同用户/组织
lease.provider === "aws" && lease.target === "macos"
leaseHostID(lease) === hostID                   // 同一台物理主机
serverType 可选的精确匹配
```

**重用的前置条件检查**：
1. **能力匹配**：若租约历史不支持 `desktop/browser/code` 能力，新请求不能要求该能力
2. **Server Type 继承**：若未显式指定 `serverTypeExplicit`，从保留租约继承类型
3. **SSH Key 继承**：`providerKey` 从保留租约继承，确保 SSH 访问连续性

### 4.2 租约重新激活流程

当检测到 `retainedMacHostLease` 时，进入重新激活路径：

1. **排他性锁**：`runExclusive` 确保并发安全
2. **状态验证**：确认当前租约仍为 `released` 状态，未被其他请求占用
3. **Create Attempt 检查**：处理并发创建竞态
4. **租约重建**：
   - 清除 `releasedAt/endedAt/releaseDeletesServer` 等终止字段
   - 重置 `state: "provisioning"`、`createdAt/updatedAt`
   - 重新计算 `expiresAt`
   - 保留 `cloudID`、`hostID`、`providerKey`
5. **网络配置**：重新注入 SSH Source CIDRs
6. **成本检查**：`enforceCostLimitUsage` 防止超额
7. **持久化**：`putLease` + `markAWSIngressReconcilePending`

**关键设计**：保留的是"租约对主机的所有权声明"，而非主机本身。即使主机被 AWS 回收，租约记录仍可追溯到历史归属。

---

## 5. 管理员接口（adminMacHostsRoute）

Coordinator 服务端暴露完整的 Mac Host 管理 REST API：

### 5.1 端点设计

```
GET  /admin/aws/mac-hosts                 → 列出所有 Mac Host
GET  /admin/aws/mac-hosts/offerings       → 列出可用实例类型 offerings
GET  /admin/aws/mac-hosts/quota           → 查询配额使用情况
POST /admin/aws/mac-hosts/dry-run         → 干跑分配检测
POST /admin/aws/mac-hosts                 → 主动分配新主机
DELETE /admin/aws/mac-hosts/{hostID}      → 释放指定主机
```

### 5.2 分配流程（POST）

1. **输入验证**：
   - `type` 必须匹配 `mac*.metal` 格式
   - `availabilityZone` 必须属于目标 region
   - 生成 `clientToken`（默认 `crabbox-mac-host-{leaseID}`）

2. **容量探测**：
   - 若未指定 AZ，遍历所有 `offerings` 逐个尝试分配
   - 遇到第一个成功的 AZ 立即返回（短路策略）

3. **错误聚合**：
   - 多 AZ 尝试失败时，返回所有 AZ 的错误详情
   - 便于诊断配额/容量问题

### 5.3 释放流程（DELETE）

释放操作有严格的**所有权验证**：

```typescript
// 1. 查找精确匹配的保留租约
ownershipLease = find lease where:
  provider === "aws" && !isRegisteredLease
  region === region && leaseHostID(lease) === hostID

// 2. 账户归属验证
claimedAccount = /^aws:account:(\d{12})$/.exec(lease.providerScope)?.[1]

// 3. 标签一致性验证
host.tags["crabbox"] === "true" && host.tags["created_by"] === "crabbox"

// 4. 释放操作
released = await client.releaseMacHost(hostID)
// 清除租约中的 hostID 字段
delete releasedLease.hostId
delete releasedLease.hostID
await this.putLease(releasedLease)
```

**安全设计**：
- 非管理员用户不能手动指定 `hostID`（防止资源盗用）
- 只能释放自己组织/账户下保留的主机
- 标签不一致时拒绝操作，防止误删他人资源

---

## 6. 配额管理

### 6.1 配额查询策略

`listMacHostQuotas` 采用两级查询：

1. **精确匹配**：通过 `awsMacHostQuotaSpecs[family]` 查找特定型号的 quota code
2. **模糊回退**：若精确匹配失败，查询所有 `Running Dedicated * Mac Hosts` 配额
3. **排序**：精确型号优先，然后按名称排序

**支持的配额型号映射**：
- `mac1` → `L-A8448DC5`
- `mac2` → `L-5D8DADF5`
- `mac2-m1ultra` → `L-AE4D744C`
- `mac2-m2` → `L-B90B5B66`
- `mac2-m2pro` → `L-14F120D1`
- `mac-m3ultra` → `L-7108A7B5`
- `mac-m4` → `L-2CBA8B92`
- `mac-m4max` → `L-D82CB68A`
- `mac-m4pro` → `L-6919FC30`

### 6.2 配额错误处理

配额查询失败时返回 `502` 错误，包含原始 AWS 错误信息（脱敏后），便于管理员排查权限或服务问题。

---

## 7. 错误处理与弹性策略

### 7.1 主机错误分类

| 错误类型 | 检测函数 | 处理策略 |
|---------|---------|---------|
| `InvalidHostID.NotFound` | `isAWSInvalidHostIDError` | 重新发现新 host |
| `InsufficientCapacityOnHost` | `isAWSInsufficientCapacityOnHostError` | 重新发现新 host |
| `DryRunOperation` | 消息包含 | 正常返回，表示请求可执行 |

### 7.2 重试机制

`createServer` 中的 Mac Host 分配有自动重试逻辑：

```typescript
// 第一次尝试：使用配置的 hostID
try {
  return await run(configuredMacHostID);
} catch (error) {
  // 如果是 Mac 且遇到 host 无效或容量不足
  if (isInvalidHostOrCapacityError(error)) {
    // 重新发现可用 host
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

## 8. 标签与所有权模型

### 8.1 标签规范

所有 Crabbox 管理的 Mac Host 必须携带以下标签：

| Key | Value | 用途 |
|-----|-------|------|
| `crabbox` | `true` | 标识 Crabbox 管理的资源 |
| `created_by` | `crabbox` | 审计追踪 |
| `lease` | `{leaseID}` | 租约绑定（SSH Key 专用） |

### 8.2 所有权断言

Crabbox 通过三层机制确保资源所有权：

1. **标签匹配**：`crabbox=true && created_by=crabbox`
2. **租约记录**：Durable Object 中的 `LeaseRecord` 持久化云资源 ID
3. **账户绑定**：`providerScope` 中的 `aws:account:{accountID}` 限制操作范围

---

## 9. 与租约生命周期的集成

### 9.1 创建阶段

Mac Host 分配发生在 `createServer` 方法中，作为 `runExclusive` 屏障内的关键路径：

```
用户请求 → leaseAdmissionState（配额检查）
       → retainedMacHostLease（保留主机查找）
       → createServer（实际分配）
         ├─ discoverMacHostID（自动发现）
         ├─ allocateMacHost（主动分配）
         └─ RunInstances（启动 EC2 实例）
```

### 9.2 释放阶段

普通租约释放时，`releaseDeletesServer` 控制是否释放 Mac Host：
- `true`（默认）：租约结束 → 释放 Mac Host → `ReleaseHosts`
- `false`：租约结束但保留 Mac Host → 进入 `released` 状态，等待 `retainedMacHostLease` 重用

### 9.3 孤儿清理

`adminAWSOrphanSweep` 定期扫描无主资源：
- 扫描 `released` 状态且 `releaseDeletesServer !== false` 的租约
- 识别对应的 Mac Host 和 EC2 实例
- 批量释放未关联的 Mac Host（`macHostsReleased` 计数）

---

## 10. 关键代码路径索引

| 功能 | 文件 | 行号 |
|------|------|------|
| Mac Host 配额映射 | `aws.ts` | 45-71 |
| Mac Host 列表查询 | `aws.ts` | ~1520 |
| Mac Host 分配 | `aws.ts` | ~1550 |
| Mac Host 干跑 | `aws.ts` | ~1580 |
| Mac Host 配额查询 | `aws.ts` | ~1600 |
| Mac Host 释放 | `aws.ts` | ~1640 |
| Mac Host 发现 | `aws.ts` | 2221 |
| AZ 解析 | `aws.ts` | 2249 |
| 保留租约查找 | `fleet.ts` | 15504 |
| 保留租约验证 | `fleet.ts` | 3510-3550 |
| 租约重新激活 | `fleet.ts` | 3665-3800 |
| 管理员路由 | `fleet.ts` | 13005 |
| DELETE 所有权验证 | `fleet.ts` | 13207 |
| 租约 hostID 提取 | `fleet.ts` | 21059 |
| 注册租约判断 | `fleet.ts` | 21901 |

---

## 11. 设计亮点与可借鉴点

1. **标签驱动的资源归属**：`crabbox=true` 标签作为跨服务资源发现的基础，简单有效
2. **租约级保留**：`retainedMacHostLease` 将"主机所有权"与"租约状态"解耦，实现快速重用
3. **错误自愈**：`InsufficientCapacityOnHost` 和 `InvalidHostID` 自动重新发现，无需人工干预
4. **管理员可观测**：完整的 CRUD 接口 + 配额查询，支持平台运营
5. **安全边界**：非管理员不能 pin hostID，防止资源锁定攻击
6. **幂等性设计**：`ClientToken` + `CreateAttempt` 双重幂等，防止重复分配

---

## 12. 待深挖方向

- [ ] Mac Host 与 macOS 实例启动的完整时序（AMI 解析 → RunInstances → 等待就绪）
- [ ] Tailscale 集成：Mac Host 如何通过 Tailscale ACL 暴露给租约
- [ ] 跨 AZ 容灾策略：当主 AZ 无可用 Mac Host 时的 fallback 逻辑
- [ ] 与 Marketplace 的结算关联：Mac Host 的 hourly rate 如何计入 quote
