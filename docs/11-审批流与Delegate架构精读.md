---
title: 审批流与Delegate架构精读
summary: exec 审批 allowlist/argPattern/standing grant 字节级绑定、delegate 三层能力分级（只读起草/代发/主动）、operator 连接角色与命名角色、审批投递面矩阵
type: 方案
status: 有效
updated: 2026-08-29
---

# 11 审批流与 Delegate 架构精读

## Exec 审批（docs/tools/exec-approvals.md + src/plugin-sdk/approval-* 16 文件）

### Allowlist（每 agent 独立）

- glob 可为解析后二进制路径或裸命令名；**裸名只匹配 PATH 调用**——`rg` 匹配 PATH 里的 rg，但不匹配 `./rg` 或 `/tmp/rg`（防目录投毒二进制冒充）；信任特定位置用路径 glob
- shell 链（`echo ok && pwd`）要求**每个顶层段**都满足 allowlist
- `argPattern` 用 ECMAScript 正则语义（跨平台一致）匹配 argv[1:]，例：`pattern:"python3", argPattern:"^safe\\.py$"`——二进制信任 + 参数形状双层约束

### Standing Grants（自动化审批记忆）

cron 等自动化触发的 exec 审批走**作用域常设授权**而非写 JSON allowlist：
- 授权绑定**精确的 agent + automation + job 配置 + 操作**（命令文本、工作目录、请求的环境）
- **fail-closed 失效条件**：job 被编辑/删除、命令/工作目录/环境**差一个字节**、授权被撤销/过期、原始审批记录消失——任何变化立即退回正常询问
- 校验发生在**进程 spawn 前**：撤销/编辑落在中途也赢
- 可变文件操作数与需显式审查的命令（heredoc、严格内联 eval、审计抑制）每次仍提示

### 审批投递面矩阵

| 触发源 | 审批送达 |
| --- | --- |
| 交互运行 | 聊天渠道审批卡 |
| cron/自动化运行 | 仅送到连接的审批客户端（Control UI/macOS/iOS/Android/声明 approvals 能力的 API 客户端）；**聊天渠道永不收自动化审批**（防每次执行重复刷卡）；TUI 不渲染审批卡 |
| node 宿主自动化 | 完全无头策略（无卡），待 node 执行有自己的 standing-grant 路径 |

单飞（single-flight）设计：每个 job 同时最多一张待决卡。无人值守时立即拒绝并解释策略修法。

## Delegate 架构（docs/concepts/delegate-architecture.md）——多 Agent 委托的三层能力分级

| Tier | 能力 | 权限需求 | 风险 |
| --- | --- | --- | --- |
| 1 只读+起草 | 读邮箱/日历/文件，起草消息给人审 | 只读权限 | 最低：永不发送 |
| 2 代发 | 以自己身份代发（收件人见"Delegate on behalf of Principal"） | send-on-behalf | 中 |
| 3 主动 | 按 standing orders 定时自主执行，人异步复查 | Tier2 + cron + standing orders | 高：**必须先配硬阻断** |

**从满足需求的最低层开始，只在用例需要时升级**；Tier 3 前置硬阻断（无论指令如何都不可做的事）、工具限制、沙箱隔离、审计追踪四项先决条件。

## Operator 连接角色（docs/gateway/operator-scopes.md）

- 连接角色（Connection roles）+ 作用域层级（Scope levels）+ **命名操作员角色**（Named operator roles，可声明 `sandbox: "required"` 等不可绕过策略）+ 身份作用域授予 + 设备/节点配对审批 + 共享秘钥认证，六层完整体系
- 与 05 篇的 scopes 封闭集互证：read/write/admin/approvals/questions/pairing/talk/talk.secrets

## 设计精华（可迁移）

1. **裸命令名不匹配非 PATH 调用**——防同目录恶意二进制，简单规则挡掉一整类攻击
2. **standing grant 字节级绑定 + spawn 前校验**：审批记忆的失效判定做到字节比较，工程上干脆彻底
3. **审批投递面按触发源分流**：交互审批进聊天、自动化审批只进常驻客户端——避免自动化把聊天渠道刷成审批垃圾场
4. **delegate 三层分级 + Tier3 前置硬阻断**：给"给 AI 什么权限"提供了现成的决策框架
5. 审批卡预先声明 "Always allow 将铸造什么范围"——授权前信息对齐
