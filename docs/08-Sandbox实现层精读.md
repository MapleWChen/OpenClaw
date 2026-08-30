---
title: Sandbox实现层精读
summary: validate-sandbox-security.ts 源码级规则：宿主路径黑名单/家目录凭据子路径/seccomp与AppArmor unconfined拦截/符号链接祖先二次解析/环境变量凭据清洗/配置哈希复用
type: 方案
status: 有效
updated: 2026-08-29
---

# 08 Sandbox 实现层精读

> 源码：src/agents/sandbox/（94 个文件，2.37 万行）——文档之外的真实执行规则

## 文件地图（关键模块）

| 模块 | 职责 |
| --- | --- |
| validate-sandbox-security.ts | 危险 Docker 配置的运行时拦截 |
| sanitize-env-vars.ts | 环境变量跨沙箱边界的凭据清洗 |
| docker.ts / docker-backend.ts / podman-runtime.ts / ssh.ts / ssh-backend.ts | 四种后端实现 |
| fs-bridge*.ts（14 个文件） | 宿主↔沙箱文件桥（含路径安全、变更身份） |
| config-hash.ts | 配置指纹，决定容器复用 |
| host-paths.ts / bind-spec.ts | 宿主路径规范化与 bind 解析 |
| workspace-mounts.ts / workspace-authority.ts | 工作区挂载与权限 |
| browser.ts / novnc-auth.ts | 沙箱浏览器 + noVNC 访问认证 |
| prune.ts / manage.ts | 容器生命周期修剪 |

## validate-sandbox-security.ts：硬黑名单（威胁模型：本地可信配置，防脚枪与配置注入）

**宿主路径黑名单**（永不进容器）：
- `/etc`、`/proc`、`/sys`、`/dev`、`/root`、`/boot`、`/run`、`/var/run`（含 macOS `/private/*` 变体）
- docker.sock 的所有常见位置（`/var/run/docker.sock` 等 5 个）

**家目录凭据子路径黑名单**：`.aws`、`.cargo`、`.config`、`.docker`、`.gnupg`、`.netrc`、`.npm`、`.ssh`——从 HOME/USERPROFILE/OPENCLAW_HOME 多个根逐一展开（带缓存，缓存键含全部家目录候选）。

**其他硬规则**：
- `seccomp: unconfined` 与 `apparmor: unconfined` 一律拒绝
- 挂 `/` 永不安全；**非绝对路径源**（相对路径/卷名）直接拒绝——"难以安全校验的东西不给过"
- **双向路径包含检查**：bind 源既是黑名单子路径会被拒，bind 源**覆盖**黑名单路径（父挂载）同样被拒——注释点名"父挂载可暴露 HOME 凭据或 docker.sock 目录"
- 符号链接逃逸：归一化路径查一遍 + 经最深存在祖先解析后的规范路径再查一遍（与文档宣称的两遍校验一致）
- 容器内保留目标路径（/workspace 等）不可被 bind 覆盖

## sanitize-env-vars.ts：环境变量凭据清洗

跨沙箱边界前过滤：显式块名单（20+ 正则：各家 API key、bot token、AWS 秘钥、OPENCLAW_GATEWAY_TOKEN、`_ADMIN_KEY$` 后缀、SecretEnvName 通用模式）+ 秘钥系统已知变量名动态清单；白名单放行基本进程变量（PATH/HOME/LANG/TERM/TZ/NODE_ENV…）；单变量值上限 32KiB；strictMode 可选。

**设计取向**：不猜"哪些变量危险"（黑名单不够就加模式），同时从秘钥子系统拉取已知秘钥名做动态拦截——静态黑名单 + 动态秘钥感知双层。

## config-hash.ts：容器复用指纹

SHA-256 归一化哈希（undefined 与对象键序归一，语义相等的配置同哈希）；输入含 docker 配置、env 策略 epoch、workspace 访问、挂载格式版本、createArgs epoch——**安全/挂载/workspace/镜像策略任何一项变化都强制重建容器**。策略 epoch（如 "explicit-config-env-v1"）是强制失效开关：不改配置也能靠 bump epoch 让全部旧容器作废。

## 值得借鉴的模式

1. **黑名单双向包含检查**（子路径 + 覆盖父路径）是多数自研沙箱校验漏掉的点
2. **策略 epoch 强制作废机制**：安全策略升级时不需要逐容器迁移，bump epoch 即全局重建
3. 凭据清洗的**静态黑名单 + 动态秘钥感知**双层结构
4. "难以安全校验就拒绝"的默认（非绝对路径 bind 直接拒）
