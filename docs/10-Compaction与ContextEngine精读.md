---
title: Compaction与ContextEngine精读
summary: 工具对保持整块/CJK 感知分块/847 字节省略预算/safeguard 质量门与失败保留原文/provider 溢出错误模式库/可插拔压缩引擎与 ownsCompaction
type: 方案
status: 有效
updated: 2026-08-29
---

# 10 Compaction 与 ContextEngine 精读

## 压缩（Compaction）机制（docs/concepts/compaction.md）

基本流程：旧回合→摘要条目→存入 transcript→保留近期消息原文；**磁盘上全量历史永不删**，压缩只改模型下一轮看到的内容。

### 实现细节（工程含金量高的部分）

1. **工具对保持**：压缩切点若落在工具块中间，边界自动移动保证 toolCall 与 toolResult 成对保留——防止孤儿工具调用破坏对话结构
2. **CJK 感知分块**：内置摘要器对中日韩字符在消息文本和工具参数中都做宽度感知的预算估算
3. **省略预算精确到字节**：图片等非文本输入用标记替代（"[image data omitted from summary input]"，**不谎称模型看过**）；前 8 条受影响消息每条最多 2 个固定标记，其余用一条聚合声明；新增标记+角色标签+分隔符总计 ≤**847 UTF-8 字节**/请求并计入 token 估算。自定义压缩 provider 仍收到原始内容
4. **safeguard 质量门**（新配置默认）：最终摘要预算先于校验应用；必需标题必须留在正文、pending 询问和精确标识符必须留在将存储的原文里；不合格输出只有有限次纠正尝试，**全部失败则压缩中止、保留原始历史**——宁可上下文爆也不写坏摘要
5. **溢出恢复**：匹配数十种 provider 专属溢出错误串（Anthropic/OpenAI/Bedrock/Gemini/Ollama/OpenRouter…），上下文溢出报错→压缩→重试一条龙
6. 压缩前自动提醒 agent 把重要笔记存入 memory 文件——compaction 与 memory 的接力设计
7. 直接命令的后置维护：成功回合记录后（保护 pending 回复的前提下）跑同样的用量检查，下一条命令即用压缩后上下文；失败只告警，完成回复照常返回

## Context Engine（可插拔上下文引擎，src/context-engine/）

- registry + runtime-settings + quarantine-health 的注册表架构；legacy 引擎保留、插件引擎可注册
- **ContextEngine 接口**关键能力之一是 `ownsCompaction`——引擎可以声明接管压缩所有权（与 Codex app-server 的"原生压缩 + OpenClaw 通知"对照：运行时所有权契约在上下文域的延续）
- **失败隔离**：引擎崩溃不影响主循环（quarantine 健康检查把坏引擎隔离）
- delegate.ts 提供子代理生命周期钩子（可选 subagent lifecycle + system prompt 增补）

## 与 Codex（40 号项目）对照

| | OpenClaw | Codex |
| --- | --- | --- |
| 压缩触发 | 用量阈值 + 溢出错误恢复 + 手动 /compact | token 预算阈值 |
| 质量保障 | safeguard 校验 + 失败保留原文 | InitialContextInjection 训练对齐 |
| 字符宽度 | CJK 感知 | — |
| 所有权 | 可下放给 context engine / 原生运行时 | core 引擎自有 |
| 省略预算 | 847 字节精确封顶 | — |

## 可借鉴清单

1. **压缩失败保留原文**是正确默认：坏摘要比满上下文危害大得多
2. 工具对完整性约束应在压缩器里做硬保证而非尽力而为
3. 溢出错误模式库按 provider 维护（数十种字符串），是跨供应商 agent 的必备资产
4. 省略标记不谎称模型看过数据——诚实性约束写进 prompt 边界
