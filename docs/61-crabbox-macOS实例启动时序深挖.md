---
title: Crabbox macOS实例启动时序深挖
summary: AWS Mac Dedicated Host上macOS实例的完整启动时序：AMI解析、Mac Host绑定、RunInstances、SSM等待、Bootstrap执行的代码级分析
type: 方案
status: 有效
updated: 2026-08-30
---

# Crabbox macOS 实例启动时序深挖

## 1. 概述

macOS 是 Crabbox 支持的最复杂的启动目标之一，涉及 **Mac Dedicated Host 绑定**、**专用 AMI 解析**、**SSM 远程引导** 三个特殊环节。与 Linux/Windows 相比，macOS 启动时序有更多 AWS 平台约束和最终一致性等待。

**完整时序概览**：

```
租约请求
  → AMI 解析（macOS 专用查询模式）
  → Mac Host 发现/分配（dedicated host 绑定）
  → RunInstances（Placement.HostId + Tenancy=host）
  → waitForServerIP（EC2 网络地址轮询，10分钟）
  → waitForSSMOnline（SSM 托管节点注册，10分钟）
  → runSSMBootstrap（SSM SendCommand 执行 bootstrap，15分钟）
  → 租约状态更新为 active
```

---

## 2. AMI 解析策略

### 2.1 macOS AMI 查询模式

macOS 不使用通用的 `resolveLatestAMI`，而是通过 `awsMacOSAMIQuery` 生成专用查询：

```typescript
function awsMacOSAMIQuery(serverType: string): {
  name: string;
  architecture: "arm64_mac" | "x86_64_mac";
} {
  if (serverType.startsWith("mac1.")) {
    return { name: "amzn-ec2-macos-14.*", architecture: "x86_64_mac" };
  }
  if (serverType.startsWith("mac-m")) {
    return { name: "amzn-ec2-macos-15.*-arm64", architecture: "arm64_mac" };
  }
  return { name: "amzn-ec2-macos-14.*-arm64", architecture: "arm64_mac" };
}
```

**型号到 AMI 的映射规则**：

| 实例类型前缀 | macOS 版本 | 架构 |
|-------------|-----------|------|
| `mac1.*` | macOS 14 (Sonoma) | x86_64_mac |
| `mac-m*` (M3/M4 系列) | macOS 15 (Sequoia) | arm64_mac |
| 其他 mac2.* | macOS 14 (默认回退) | arm64_mac |

**关键设计**：AWS 的 macOS AMI 命名遵循 `amzn-ec2-macos-{version}-{arch}` 模式，Crabbox 通过通配符查询最新可用镜像。

### 2.2 AMI 解析优先级

```
1. config.awsSnapshot → registerSnapshotImage → waitForImageAvailable (transient AMI)
2. config.awsAMI || CRABBOX_AWS_AMI → 直接使用
3. 默认：resolveLatestAmazonAMI(query.name, query.architecture)
```

**快照注册流程**（当使用 `awsSnapshot` 时）：
1. 调用 `registerSnapshotImage` 创建 transient AMI，名称格式 `crabbox-{leaseID}-{timestamp}`
2. 轮询 `waitForImageAvailable`，最多 10 分钟，5 秒间隔
3. AMI 状态必须为 `available`，否则抛出错误
4. 注册时携带标签：`crabbox=true`、`transient_checkpoint_snapshot={snapshotID}`

### 2.3 缓存机制

对于多实例类型候选（candidates），AMI 解析结果按 `{query.name}\0{query.architecture}` 缓存：

```typescript
const cacheKey = `${query.name}\0${query.architecture}`;
if (cached) return cached;
const imageID = await this.resolveLatestAmazonAMI(...);
imageCache.set(cacheKey, imageID);
```

**目的**：避免对同一 macOS AMI 重复调用 `DescribeImages`，减少 API 限流风险。

---

## 3. Mac Host 绑定策略

### 3.1 Pinned Host 类型推断

当用户显式指定 `hostID` 或 `awsMacHostID` 时，必须验证实例类型与 Host 硬件家族匹配：

```typescript
const pinnedMacHostID = config.target === "macos"
  ? config.hostID || config.awsMacHostID
  : "";
const pinnedMacHostType = pinnedMacHostID
  ? await this.macHostInstanceType(pinnedMacHostID)
  : "";

if (pinnedMacHostType && config.serverTypeExplicit &&
    pinnedMacHostType !== config.serverType) {
  throw new Error(
    `EC2 Mac Dedicated Host ${pinnedMacHostID} requires ${pinnedMacHostType}, not requested ${config.serverType}`
  );
}
```

**约束**：Mac Dedicated Host 一旦分配，只能运行其硬件家族对应的实例类型。Crabbox 在启动前拦截不匹配的请求。

### 3.2 实例类型候选列表

```
若 pinnedMacHostType 存在 → 仅使用该类型
否则 → awsLaunchCandidates(config)
  ├─ 配置的 awsInstanceTypes（显式列表）
  ├─ serverTypeExplicit → [serverType]
  ├─ 基于 target/class 的 profile 候选
  └─ policy fallback（macOS 无默认 fallback）
```

**macOS 特殊规则**：若 `class` 不是 canonical provider class，profile 候选会通过 `uniqueProviderMachineCandidates` 扩展，允许非标准实例类型。

### 3.3 RunInstances 绑定

在 `createServer` 的 `run` 闭包中：

```typescript
if (config.target === "macos") {
  const hostID = macHostID || await this.discoverMacHostID(...);
  params["Placement.HostId"] = hostID;
  params["Placement.Tenancy"] = "host";
}
```

**关键参数**：
- `Placement.HostId`：指定 Mac Dedicated Host ID
- `Placement.Tenancy`：必须为 `"host"`，表示专用主机 tenancy

---

## 4. 启动后等待时序

### 4.1 网络地址等待（waitForServerIP）

```typescript
async waitForServerIP(instanceID: string, allowPrivateAddress = false): Promise<ProviderMachine> {
  const deadline = Date.now() + 600_000; // 10 分钟
  while (Date.now() < deadline) {
    server = await this.getServer(instanceID); // EC2 DescribeInstances
    const address = server?.host || (allowPrivateAddress ? server?.privateHost : "");
    if (server && address) return { ...server, host: address };
    await sleep(5_000);
  }
  throw new Error(`timed out waiting for AWS instance network address: ${instanceID}`);
}
```

**轮询策略**：
- 超时：10 分钟
- 间隔：5 秒
- 容错：`InvalidInstanceID.NotFound` 视为"尚未注册"，继续轮询

### 4.2 SSM 托管节点就绪（waitForSSMOnline）

macOS 实例通过 SSM Agent 进行远程管理，需要等待 SSM 注册完成：

```typescript
async waitForSSMOnline(instanceID: string): Promise<void> {
  const deadline = Date.now() + 10 * 60_000; // 10 分钟
  while (Date.now() < deadline) {
    result = await this.ssm("DescribeInstanceInformation", {
      Filters: [{ Key: "InstanceIds", Values: [instanceID] }],
      MaxResults: 5,
    });
    const instances = items(result["InstanceInformationList"]).map(record);
    if (instances.some(i => i.InstanceId === instanceID && i.PingStatus === "Online")) {
      return;
    }
    await sleep(5_000);
  }
  throw new Error(`timed out waiting for AWS SSM managed-node readiness: ${instanceID}`);
}
```

**关键点**：
- SSM 注册是**最终一致**的，通常需要 30-120 秒
- `PingStatus === "Online"` 表示 SSM Agent 已启动并成功连接到 AWS 后端
- `InvalidManagedNodeID` 错误被视为"尚未注册"，继续轮询

### 4.3 Bootstrap 执行（runSSMBootstrap）

通过 SSM `SendCommand` 执行远程脚本：

```typescript
const bootstrapScript = [
  "set -euo pipefail",
  "cloud-init status --wait",       // 等待 cloud-init 完成
  "/usr/local/bin/crabbox-ready",    // Crabbox 自定义就绪检查
  command,                           // 用户自定义命令（如 tailscale up）
].join("\n");

await this.ssm("SendCommand", {
  DocumentName: "AWS-RunShellScript",
  InstanceIds: [instanceID],
  Parameters: { commands: [guardedCommand], executionTimeout: ["900"] },
  TimeoutSeconds: 900,
  CloudWatchOutputConfig: { ... },
});
```

**执行流程**：
1. `cloud-init status --wait`：确保 cloud-init 完成所有初始化模块
2. `/usr/local/bin/crabbox-ready`：Crabbox 自定义就绪检查（可能是磁盘/网络/SSH 准备）
3. `command`：实际的工作负载命令（如 tailscale up、workspace 同步等）

**状态轮询**：
- 超时：17 分钟（`deadline = Date.now() + 17 * 60_000`）
- 间隔：2 秒
- 状态转换：`Pending` → `InProgress` → `Success`/`Failed`/`TimedOut`/`Cancelled`
- `InvocationDoesNotExist` 视为"尚未开始"，继续轮询

---

## 5. 完整启动时序（正常路径）

```
T+0s     租约创建，prepareTailscaleConfig（若启用）
T+1s     Mac Host 发现/分配
T+2s     AMI 解析（macOS 专用查询）
T+3s     RunInstances（绑定 HostId + Tenancy=host）
T+3-5s   EC2 实例状态 pending → running
T+5-60s  waitForServerIP（网络地址分配）
T+30-180s waitForSSMOnline（SSM Agent 注册）
T+60-300s runSSMBootstrap（cloud-init + crabbox-ready + 用户命令）
T+300s   租约状态 active，SSH/Tailscale 可用
```

**关键观察**：
- macOS 实例启动总时间通常 **5-10 分钟**（远高于 Linux 的 1-2 分钟）
- 主要延迟来自：
  1. Mac Dedicated Host 分配（若需主动分配）
  2. macOS AMI 启动较慢（Apple Silicon 虚拟化层初始化）
  3. SSM Agent 注册延迟
  4. cloud-init 在 macOS 上的执行时间

---

## 6. 错误处理与弹性

### 6.1 Mac Host 竞态处理

```typescript
try {
  return await run(configuredMacHostID);
} catch (error) {
  if (isInvalidHostOrCapacityError(error)) {
    const discovered = await this.discoverMacHostID(
      config.serverType,
      configuredMacHostID || lastMacHostID,  // 排除失败的 host
      macHostAvailabilityZone
    );
    return run(discovered);  // 自动重试
  }
  throw error;
}
```

**触发条件**：
- `InvalidHostID.NotFound`：指定的 Host ID 无效（可能已被释放）
- `InsufficientCapacityOnHost`：Host 容量不足（可能被其他请求抢占）

### 6.2 SSM 错误分类

| 错误 | 处理策略 |
|------|---------|
| `InvocationDoesNotExist` | 继续轮询（命令尚未开始） |
| `InvocationIDNotFound` | 继续轮询（实例尚未准备好） |
| `ManagedNodeIDNotFound` | 继续轮询（SSM 尚未识别实例） |
| 其他错误 | 抛出异常，终止启动 |

### 6.3 Bootstrap 超时保护

- SSM `SendCommand` 本身超时：900 秒（15 分钟）
- 状态轮询超时：17 分钟
- `executionTimeout`：900 秒（命令执行超时）
- 脚本长度限制：24 KB

---

## 7. macOS 与 Linux 启动对比

| 阶段 | Linux | macOS |
|------|-------|-------|
| AMI 解析 | 通用 Ubuntu/Amazon Linux | 专用 macOS AMI（`amzn-ec2-macos-*`） |
| 主机绑定 | 无（共享硬件） | Mac Dedicated Host（`Placement.HostId`） |
| 启动后等待 | SSH 端口检查 | SSM 在线检查（macOS 无 SSM？需验证） |
| 远程执行 | SSH + rsync | SSM SendCommand |
| Bootstrap | SSH 脚本 | SSM RunShellScript |
| 总时间 | 1-2 分钟 | 5-10 分钟 |
| Tailscale | 支持（pinned/package） | 不支持（仅 Linux） |

**注意**：macOS 实例的 SSM 支持需要验证。AWS SSM Agent 在 macOS 上可用，但可能需要额外的 IAM 权限和实例配置。

---

## 8. 安全设计

### 8.1 临时 AMI 清理

当使用快照创建 transient AMI 时：

```typescript
// 注册时标记
TagSpecification.3.Key = "transient_checkpoint_snapshot"
TagSpecification.3.Value = snapshotID

// 注销 AMI 后删除快照（带指数退避）
for attempt in 0..snapshotDeleteBackoffMs.length:
  DeleteSnapshot(snapshotID)
  sleep(backoffMs[attempt])
```

**退避策略**：`[1000, 2000, 4000, 8000, 15000, 30000]` ms，共 6 次尝试，总计约 75 秒。

### 8.2 SSM 命令审计

- `CloudWatchOutputConfig`：所有 SSM 命令输出自动发送到 CloudWatch Logs
- `Comment`：标记为 `Crabbox workspace {leaseID}`，便于追溯
- `executionTimeout`：900 秒硬限制，防止 runaway 脚本

### 8.3 凭证边界

- SSM 使用 IAM Role 而非长期凭证
- `crabbox-ready` 脚本运行在租约上下文中，受限于租约权限
- bootstrap 脚本通过 stdin 传递 auth key，不落盘

---

## 9. 关键代码路径索引

| 功能 | 文件 | 行号 |
|------|------|------|
| macOS AMI 查询 | `aws.ts` | 3221 |
| AMI 解析入口 | `aws.ts` | 930-1000 |
| 快照注册 | `aws.ts` | ~1760 |
| AMI 可用等待 | `aws.ts` | ~1790 |
| Host 类型推断 | `aws.ts` | 933-945 |
| RunInstances 绑定 | `aws.ts` | 1931-1954 |
| 网络地址等待 | `aws.ts` | 1135 |
| SSM 就绪等待 | `aws.ts` | 1158 |
| Bootstrap 执行 | `aws.ts` | 1217 |
| Host 竞态处理 | `aws.ts` | 1989-1993 |
| Host 发现 | `aws.ts` | 2221 |
| AZ 解析 | `aws.ts` | 2249 |
| Quota 预检查 | `aws.ts` | ~1600 |

---

## 10. 设计亮点与可借鉴点

1. **AMI 缓存键设计**：`{name}\0{architecture}` 双维度缓存，避免重复查询
2. **Host 类型推断前置**：在 `createServer` 早期拦截类型不匹配，避免 wasteful RunInstances 调用
3. **SSM 异步执行+轮询**：解耦命令发送与状态收集，支持长时 bootstrap
4. **CloudWatch 审计**：所有 bootstrap 输出自动入库，支持事后排查
5. **三层超时保护**：SSM command timeout + 轮询 deadline + 脚本 executionTimeout，防止资源泄漏
6. **竞态自愈**：`InvalidHostID` 和 `InsufficientCapacityOnHost` 自动重新发现并重试

---

## 11. 待深挖方向

- [ ] Tailscale 与 Pond SSH-mesh 的深度集成细节（57号文档已覆盖 Pond，需补充两者的协同）
- [ ] macOS 实例的 Tailscale 支持路线图（当前明确不支持）
- [ ] Tailscale ACL 策略如何与 Crabbox 租约权限模型映射
- [ ] Exit Node 的实际使用场景与性能影响
- [ ] 与 Marketplace 的结算关联：Mac Host 的 hourly rate 如何计入 quote
