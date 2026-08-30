---
title: Fleet/Worker云执行与Crabbox集成
summary: src/fleet 容器运行时抽象（cell profile/backup/doctor/service）、worker 角色封闭协议、Crabbox 作为 OpenShell 云沙箱后端的集成点
type: 方案
status: 有效
updated: 2026-08-29
---

# 19 Fleet/Worker 云执行与 Crabbox 集成

## Fleet（src/fleet/）

Fleet 是 OpenClaw 的**容器化远程执行**管理层，负责在云环境中按需创建/管理/销毁 OpenClaw 运行时容器。

**核心类型与模块**：

| 模块 | 职责 |
| --- | --- |
| cell-profile.ts | 单元格（cell）配置：容器镜像、磁盘大小、租户 ID、网络、环境变量、端口分配 |
| service.runtime.ts | 容器运行时抽象（createFleetContainerRuntime）——底层可能是 Docker/Podman/Kubernetes |
| containers.runtime.ts | 容器生命周期（创建/启动/停止/删除/检查） |
| backup.runtime.ts | 单元格备份与恢复（backupFleetCell / restoreFleetCell） |
| doctor.runtime.ts | Fleet 自愈（配置验证、服务状态检查） |
| registry.ts | Fleet 服务注册表（已注册的云执行宿主） |
| service-removal.runtime.ts | 服务移除（安全清理） |

**关键设计**：
- `validateCellContainerProfile` / `validateFleetImage` / `validateDiskSize` / `validateTenantId`：启动前配置校验
- `cellContainerName` / `cellDataDir` / `cellNetworkName` / `cellAuthSecretDir`：容器命名与目录约定
- `FLEET_ATTEMPT_LABEL` / `FLEET_OWNER_LABEL` / `FLEET_TENANT_LABEL`：Kubernetes-style 标签体系
- `buildCellEnvironment`：单元格环境变量构建（注入凭据/配置/端点）
- `allocateHostPort`：宿主机端口分配

**Worker 角色**（docs/gateway/protocol.md）：
- `role: worker` 是第三种连接角色（operator / node 之外）
- 云执行宿主，走**专用封闭 worker 协议**——与普通 node 的 capabilities 协议隔离
- Worker 不暴露 camera/screen 等本地能力，只暴露计算资源

## Crabbox 集成

Crabbox 是 OpenClaw 的**云沙箱执行后端**，独立仓库（https://github.com/openclaw/crabbox），不在当前 monorepo。

**集成点**（src/ 中引用 crabbox 的位置）：
- `src/agents/sandbox/ssh.test.ts`：SSH 后端测试引用 Crabbox 作为远程沙箱目标
- `src/commands/doctor-lint.test.ts`：doctor 诊断中检查 Crabbox 相关配置
- `src/config/zod-schema.cloud-workers.test.ts`：cloud-workers 配置 schema（Crabbox 作为云 worker 后端）
- `src/flows/bundled-health-checks.test.ts`：bundled health checks 包含 Crabbox 健康探针
- `src/gateway/server-methods/environments.test.ts`：Gateway environments 方法（管理云执行环境）

**沙箱后端矩阵**（docs/gateway/sandboxing.md）：

| 后端 | 本地/远程 | 说明 |
| --- | --- | --- |
| Docker | 本地 | 默认，最成熟 |
| Podman | 本地 | Docker 替代 |
| SSH | 远程 | 任意 SSH 可达主机 |
| OpenShell (Crabbox) | 云 | Crabbox 托管的沙箱，镜像/网络/工作区由 Crabbox 管理 |

Crabbox 在 VISION.md 中被明确为**云沙箱能力的专属位置**："Cloud-based sandbox providers as OpenClaw plugins; implement provider support in Crabbox instead"——核心不直接实现云沙箱，全部下沉到 Crabbox。

## 设计要点

1. **Fleet = 计算资源调度，Crabbox = 沙箱执行**：Fleet 管"在哪跑"，Crabbox 管"怎么安全跑"
2. Worker 协议封闭：与 node 的 capabilities 协议隔离，防止云执行宿主误声明本地能力
3. 单元格（cell）命名约定 + Kubernetes 标签体系 → 多租户隔离
4. backup/restore 内建 → 单元格状态可迁移
5. doctor 自愈 → 云环境配置漂移可自动修复
