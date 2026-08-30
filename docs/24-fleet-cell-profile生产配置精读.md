---
title: fleet cell-profile 生产配置精读
summary: Fleet 容器运行时精读：cell profile 数据模型、端口分配策略、环境变量注入、磁盘限制、容器运行时抽象（Docker/Podman）、doctor 健康检查、backup/restore 机制
status: 有效
type: 报告
updated: 2026-08-29
---

# fleet cell-profile 生产配置精读

## 概览

`src/fleet/` 是 OpenClaw 的 Fleet 容器运行时抽象层，约 6 个文件、2,300 行 TypeScript。它提供了一套完整的 cell（容器实例）生命周期管理，包括创建、启动、停止、备份、恢复、健康检查。

### 文件规模

| 文件 | 行数 | 职责 |
|------|------|------|
| `cell-profile.ts` | 333 | Cell 配置数据模型与校验 |
| `containers.runtime.ts` | 801 | 容器运行时抽象（Docker/Podman） |
| `service.runtime.ts` | 800 | Cell 服务生命周期管理 |
| `service-support.runtime.ts` | ~600 | Cell 操作辅助函数 |
| `registry.ts` | 307 | Fleet 注册表（SQLite 持久化） |
| `doctor.runtime.ts` | 387 | 健康检查 |
| `backup.runtime.ts` | 805 | 备份/恢复机制 |

## Cell Profile 数据模型

### 核心类型

```typescript
export interface CellContainerProfile {
  tenantId: string;
  containerName: string;
  networkName: string;
  image: string;
  runtime: FleetContainerRuntimeName;  // "docker" | "podman"
  hostPort: number;
  dataDir: string;
  authSecretDir: string;
  ownerId: string;
  attemptId: string;
  memory: string;
  cpus: string;
  diskSize?: string;
  pidsLimit: number;
  environment: Readonly<Record<string, string>>;
  containerUser?: 
    | { mode: "numeric"; uid: number; gid: number }
    | { mode: "podman-keep-id"; uid: number; gid: number };
  selinuxRelabel: boolean;
}
```

### 常量定义

```typescript
const FLEET_BASE_PORT = 19_100;
export const FLEET_GATEWAY_PORT = 18_789;
const FLEET_CONTAINER_HOME = "/home/node";
const FLEET_CONTAINER_STATE_DIR = "/home/node/.openclaw";
const FLEET_CONTAINER_AUTH_SECRET_DIR = "/home/node/.config/openclaw";
```

**设计要点**：
- 默认镜像：`ghcr.io/openclaw/openclaw:latest`
- 默认端口起始：19100（避免与 Gateway 18789 冲突）
- 容器内用户：`/home/node`（UID 1000）

## 端口分配策略

### allocateHostPort

```typescript
export function allocateHostPort(usedPorts: Iterable<number>, requestedPort?: number): number {
  const used = new Set(usedPorts);
  if (requestedPort !== undefined) {
    const port = validateHostPort(requestedPort);
    if (used.has(port)) {
      throw new Error(`Host port ${port} is already allocated to another fleet cell.`);
    }
    return port;
  }

  for (let port = FLEET_BASE_PORT; port <= MAX_TCP_PORT; port += 1) {
    if (!used.has(port)) {
      return port;
    }
  }
  throw new Error(`No free fleet host ports remain from ${FLEET_BASE_PORT} to ${MAX_TCP_PORT}.`);
}
```

**设计要点**：
- 自动分配：从 19100 开始线性扫描
- 手动指定：直接校验是否冲突
- 端口范围：1-65535，但建议使用 19100+ 避免与系统服务冲突

## 环境变量注入

### buildCellEnvironment

```typescript
export function buildCellEnvironment(
  token: string,
  userEnv: Readonly<Record<string, string>>,
): Record<string, string> {
  if (hasInvalidEnvironmentFileValue(token)) {
    throw new Error("Gateway token must not contain line breaks or null bytes.");
  }
  for (const key of Object.keys(userEnv)) {
    if (!ENV_KEY_PATTERN.test(key)) {
      throw new Error(`Invalid cell environment key: ${key}`);
    }
    if (RESERVED_ENV_KEYS.has(key)) {
      throw new Error(`Cell environment cannot override fleet-managed variable ${key}.`);
    }
    if (hasInvalidEnvironmentFileValue(userEnv[key] ?? "")) {
      throw new Error(`Cell environment value for ${key} must be one line.`);
    }
  }
  return {
    HOME: FLEET_CONTAINER_HOME,
    OPENCLAW_HOME: FLEET_CONTAINER_HOME,
    OPENCLAW_STATE_DIR: FLEET_CONTAINER_STATE_DIR,
    OPENCLAW_CONFIG_PATH: `${FLEET_CONTAINER_STATE_DIR}/openclaw.json`,
    OPENCLAW_WORKSPACE_DIR: `${FLEET_CONTAINER_STATE_DIR}/workspace`,
    OPENCLAW_GATEWAY_TOKEN: token,
    ...userEnv,
  };
}
```

### 受保护的 Managed Env Keys

```typescript
const FLEET_MANAGED_ENV_KEYS = [
  "HOME",
  "OPENCLAW_HOME",
  "OPENCLAW_STATE_DIR",
  "OPENCLAW_CONFIG_PATH",
  "OPENCLAW_WORKSPACE_DIR",
  "OPENCLAW_GATEWAY_TOKEN",
] as const;
```

**设计要点**：
- 6 个 managed env keys 禁止覆盖
- Gateway token 禁止包含换行或 null 字节
- 用户环境变量必须符合 `^[A-Za-z_][A-Za-z0-9_]*$` 模式

## 磁盘限制

### validateDiskSize

```typescript
export function validateDiskSize(value: string): string {
  const normalized = value.trim();
  const numeric = Number.parseFloat(normalized);
  if (
    !/^[0-9]+(?:\.[0-9]+)?(?:b|k|kb|m|mb|g|gb|t|tb)?$/iu.test(normalized) ||
    !Number.isFinite(numeric) ||
    numeric <= 0
  ) {
    throw new Error("--disk must be a positive size such as 10g, 512m, or 1024.");
  }
  return normalized;
}
```

**支持单位**：b、k、kb、m、mb、g、gb、t、tb（不区分大小写）

### backup 归档限制

```typescript
const DEFAULT_FLEET_BACKUP_MAX_BYTES = 16 * 1024 ** 3;  // 16 GB
const FLEET_BACKUP_MAX_ENTRIES = 1_000_000;              // 100 万条目
const MANIFEST_MAX_BYTES = 4 * 1024 * 1024;             // 4 MB
```

**设计要点**：
- 备份大小限制 16GB，防止磁盘耗尽
- 条目数限制 100 万，防止 inode 耗尽（即使总大小在限制内）
- 清单文件限制 4MB

## 容器运行时抽象

### 接口

`containers.runtime.ts` 抽象了 Docker/Podman 的差异：

```typescript
export type FleetContainerRuntime = ReturnType<typeof createFleetContainerRuntime>;
```

### 核心操作

- `createFleetContainerRuntime(runtime)`：创建运行时实例
- `buildCellCreateArgs(profile)`：构建容器创建参数
- `buildCellRunArgs(profile)`：构建容器启动参数
- `inspectContainer(runtime, containerId)`：容器状态检查
- `inspectNetwork(runtime, networkName)`：网络状态检查

### SELinux

```typescript
export function detectHostSelinux(): "enforcing" | "permissive" | "disabled" | "unknown" {
  // 检测主机 SELinux 状态
}
```

**设计要点**：
- SELinux 检测确保容器安全策略正确应用
- 容器创建时自动配置 `selinuxRelabel` 标签

## 注册表（Registry）

`registry.ts`（307 行）使用 SQLite 持久化 Fleet cell 记录。

### 数据表

```typescript
type FleetCellsTable = OpenClawStateKyselyDatabase["fleet_cells"];
type FleetCellRow = Selectable<FleetCellsTable>;
```

字段：
- `tenant_id`：租户 ID
- `created_at_ms`：创建时间戳
- `image`：容器镜像
- `runtime`：运行时（docker/podman）
- `host_port`：主机端口
- `container_name`：容器名称
- `data_dir`：数据目录

### 操作租赁

```typescript
const FLEET_OPERATION_LEASE_SCOPE = "fleet-cell-operation";
const FLEET_OPERATION_LEASE_TTL_MS = 5 * 60_000;  // 5 分钟
```

**设计要点**：
- 所有写操作（create、start、stop、restart、upgrade、backup、restore、rm）都需要获取操作租赁
- 租赁 TTL 5 分钟，超时自动释放
- 通过 `state_leases` 表实现分布式锁

## Doctor 健康检查

`doctor.runtime.ts`（387 行）实现 Fleet cell 的健康检查。

### 检查项

```typescript
type FleetDoctorFinding = {
  check: string;
  status: "pass" | "warn" | "fail";
  detail: string;
};
```

### 目录权限检查

```typescript
async function directoryFindings(params: {
  check: "data-dir" | "auth-dir";
  dir: string;
  expectedUid?: number;
}): Promise<FleetDoctorFinding[]> {
  try {
    const stat = await fs.lstat(params.dir);
    if (!stat.isDirectory() || stat.isSymbolicLink()) {
      return [finding(params.check, "fail", `${params.dir} is not a real directory.`)];
    }
    const findings = [
      (stat.mode & 0o777) === 0o700
        ? finding(params.check, "pass", `${params.dir} is a private 0700 directory.`)
        : finding(params.check, "fail", `${params.dir} has mode 0${(stat.mode & 0o777).toString(8)}; expected 0700.`),
    ];
    if (params.expectedUid !== undefined && params.expectedUid > 0 && stat.uid !== params.expectedUid) {
      findings.push(finding(`${params.check}-owner`, "warn", `${params.dir} is owned by uid ${stat.uid}; container uid is ${params.expectedUid}.`));
    }
    return findings;
  } catch (error) {
    return [finding(params.check, "fail", `${params.dir} cannot be inspected: ${error instanceof Error ? error.message : String(error)}.`)];
  }
}
```

**设计要点**：
- 严格检查目录权限（0700）
- 检查目录所有者是否与容器 UID 匹配
- 符号链接视为非法（防止 symlink 攻击）

## Backup/Restore 机制

`backup.runtime.ts`（805 行）实现 Fleet cell 的备份与恢复。

### 备份流程

```
backupFleetCell()
  ├─ 创建临时目录
  ├─ 导出容器数据卷（docker cp / podman cp）
  ├─ 创建 tar.gz 归档
  ├─ 写入 manifest（schemaVersion、tenant、createdAt、image、runtime）
  ├─ 写入备份注册表
  └─ 清理临时目录
```

### 恢复流程

```
restoreFleetCell()
  ├─ 验证 manifest
  ├─ 提取归档到目标目录
  ├─ 恢复容器配置
  ├─ 恢复 Gateway token
  └─ 启动容器
```

### 安全限制

```typescript
const DEFAULT_FLEET_BACKUP_MAX_BYTES = 16 * 1024 ** 3;  // 16 GB
const FLEET_BACKUP_MAX_ENTRIES = 1_000_000;
```

**设计要点**：
- 备份大小限制 16GB
- 条目数限制 100 万（防止 inode 耗尽）
- 使用 `tar` 流式处理，避免内存溢出
- 备份文件通过 `publishFileNoClobber()` 原子写入，防止覆盖

## 可二次开发性

**中高**。Fleet 模块是完整的容器管理抽象：

### 扩展点
1. **新增运行时**：实现 `FleetContainerRuntime` 接口
2. **自定义健康检查**：在 `doctor.runtime.ts` 添加新 check
3. **备份策略**：修改 `backup.runtime.ts` 的归档逻辑
4. **容器用户策略**：修改 `resolveContainerUser()` 实现自定义 UID/GID 映射
5. **网络模式**：支持 `bridge` / `internal` / 自定义 CNI

### 限制
- 强依赖 Docker/Podman CLI，不支持其他容器运行时
- SQLite 注册表是单文件数据库，不适合高并发场景
- 备份/恢复是同步操作，大 cell 恢复时间较长
