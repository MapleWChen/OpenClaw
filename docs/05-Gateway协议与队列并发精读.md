---
title: Gateway协议与队列并发精读
summary: WS 协议帧/角色/作用域/幂等、operator scopes 闭环、节点配对矩阵、四种队列模式与 steering 运行时边界
type: 方案
status: 有效
updated: 2026-08-29
---

# 05 Gateway 协议与队列并发精读

## 协议帧与传输（docs/gateway/protocol.md，1386 行）

- WebSocket 文本帧 + JSON；首帧强制 `connect`，非 JSON 或非 connect 首帧硬断连
- **预认证负载上限**：握手前帧 ≤64 KiB（MAX_PREAUTH_PAYLOAD_BYTES）；握手后跟随 `hello-ok.policy.maxPayload/maxBufferedBytes`
- 帧三种：req `{type,id,method,params,traceparent?}` / res `{type,id,ok,payload|error}` / event `{type,event,payload,seq?,stateVersion?}`
- 每个请求可带 **W3C traceparent**（≤128 字符），网关延续为子 trace 上下文——分布式追踪原生内建；connect 帧不建立后续 trace
- 错误结构化：`{code, message, details?, retryable?, retryAfterMs?}`；方法级授权失败用 `FORBIDDEN` + `details.code: MISSING_SCOPE`（含 missingScope/requiredScopes 完整集合）
- 副作用方法（send/agent）强制幂等键 + 服务端短期去重缓存
- `payload.large` 诊断事件只带 surface/字节大小/限制/安全原因码，**永不携带消息体、附件、原始帧、token、cookie、秘钥**

## 三种角色与 operator scopes 闭环

| 角色 | 职责 |
| --- | --- |
| operator | 控制面客户端（CLI/UI/自动化） |
| node | 能力宿主（camera/screen/canvas/system.run） |
| worker | 云执行宿主（专用封闭 worker 协议） |

Operator scopes 封闭集（src/gateway/operator-scopes.ts）：read / write / admin / approvals / questions / pairing / talk / talk.secrets。要点：

- `talk.config includeSecrets:true` 需独立 `operator.talk.secrets` 或 admin——语音凭据与普通写权限分离
- 插件可注册自定义 scope，但保留前缀 `config.*`、`exec.approvals.*`、`wizard.*`、`update.*` 永远解析为 operator.admin
- 方法 scope 只是第一道闸：`/config set` 等持久化命令还要过命令级检查（admin）

## 节点配对审批矩阵（node-pairing-authz.ts）

配对审批在方法 scope 之上按**声明的命令**追加要求：

| 声明命令 | 额外要求 |
| --- | --- |
| 无 | operator.pairing |
| 普通命令 | pairing + write |
| 含 system.run / browser.proxy / fs.listDir 等高危 | pairing + **admin** |

高危命令（任意代码执行、浏览器代理、文件列举）强制 admin 级审批——能力声明与权限等级挂钩，不靠事后审计。

## 队列模式与 steering（docs/concepts/queue*.md）

活动 run 期间入站消息的四种处置：

| 模式 | 行为 |
| --- | --- |
| steer | 注入活动运行时；已完成工具放行、未启动的顺序调用跳过，下一个工具启动点/模型决策点前可见 |
| followup | 不转向，排入当前 run 结束后的后续回合 |
| collect | 防抖窗口内合并为**单个**后续回合；不同渠道/线程的消息分别排干以保路由 |
| interrupt | 中止当前 run，直接跑最新消息 |

运行时边界细节：并行调用批次一旦越过启动检查点就继续执行；Codex app-server 收到批量 `turn/steer` 并在下一个模型边界应用。配置示例：`messages.queue: {mode:"steer", cap:20, drop:"summarize", byChannel:{discord:"collect"}, debounceMsByChannel:{discord:1000}}`。

## 设计要点提炼

1. **握手前限制 + 握手后协商**的两级负载控制，防预认证资源耗尽
2. **seq/stateVersion 事件序号**：事件不重放，客户端按 gap 刷新——用简单协议换取无状态推送
3. **能力声明驱动授权**：node 在 connect 声明 caps/commands，配对审批按声明内容分级
4. **steer 语义学**：对"工具已启动/未启动/并行批次"三种状态给出精确处置规则，避免转向撕裂正在执行的副作用——与 agent-loop 的 writer-claim 栅栏互补（栅栏防写入竞态，steering 边界防执行竞态）
