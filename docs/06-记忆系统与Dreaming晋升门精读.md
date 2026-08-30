---
title: 记忆系统与Dreaming晋升门精读
summary: dreaming.ts 源码级常量：三阶段做梦（Light/Deep/REM）、确定性校准分数线 0.75、召回次数/唯一查询双门槛、恢复路径置信度 0.97、standing intents 的 FTS 零模型匹配
type: 方案
status: 有效
updated: 2026-08-29
---

# 06 记忆系统与 Dreaming 晋升门精读

## 三阶段做梦（src/memory-host-sdk/dreaming.ts，2284 行）

记忆巩固不是单一流程，而是三个受管 cron 驱动的阶段（默认 `0 3 * * *` 每日凌晨 3 点，cron 标签 `[managed-by=memory-core.*]` 由系统托管）：

| 阶段 | 回看 | 限额 | 门槛 |
| --- | --- | --- | --- |
| **Light Dreaming**（日常整理） | 2 天 | 100 条 | 去重相似度 0.9；来源 daily/sessions/recall |
| **Deep Dreaming**（晋升核心） | 30 天 | 10 条 | 见下方晋升门 |
| **REM Dreaming**（模式提取） | 7 天 | 10 条 | 模式强度 ≥0.75 |

## Deep Dreaming 晋升门（源码常量，含校准注释）

```
MIN_SCORE = 0.75            // 确定性校准：3 天/3 查询的持久事实得 0.750-0.756
                            // 重复噪音 0.489-0.549；高相关一次性内容 0.529-0.606
MIN_RECALL_COUNT = 3        // 至少被召回 3 次
MIN_UNIQUE_QUERIES = 3      // 至少来自 3 个不同查询
RECENCY_HALF_LIFE_DAYS = 14 // 近因半衰期
MAX_PROMOTED_SNIPPET_TOKENS = 160        // 单条晋升摘要 ≤160 token
MAX_PRIOR_ENTRY_LOSS_FRACTION = 0.25     // 晋升最多挤掉既有条目 25%
```

**这是全项目最精彩的工程决策**：晋升分数线不是拍脑袋，而是基于"持久事实 vs 噪音 vs 一次性高相关"三类样本的确定性校准实验（注释里直接给出各类得分区间）。三重门槛（分数 + 召回次数 + 唯一查询数）确保只有反复被证明有用的记忆才能进入常驻上下文；160 token 上限 + 25% 挤出上限控制 curated core 的预算膨胀。

**恢复路径**（防止好记忆被误杀）：健康度 <0.35 时触发，回看 30 天、最多 20 个候选、置信度 ≥0.9 才展示、**≥0.97 才允许自动写回**——自动写入门槛比人工确认还高。

## 执行配置

三档可调：speed（fast/balanced/slow）、thinking（low/medium/high）、budget（cheap/medium/expensive）+ 可指定专用小模型/温度/超时——记忆巩固用便宜模型跑，不占主模型预算。

## Standing Intents（前瞻记忆，SQLite）

匹配路径**零模型调用**：
- 对 armed 状态的意图做确定性 FTS 关键词预过滤——候选触发项的每个词都必须出现在本轮才命中
- 单轮最多扫描 256 个作用域内候选，防噪音触发集拖慢回复路径
- 命中后在主回复注入有界隐藏上下文块（"Standing intent (created 日期): 内容"）
- fire_count / last_fired_at / cooldown / fire budget / 过期状态机；过期与冷却维护**搭便车**于既有 heartbeat/cron 钩子，不加新定时器子系统
- 引用 TriggerBench 研究（arXiv:2606.23459）：前瞻召回随上下文增长衰减——结构化匹配 + fire budget 使召回率不依赖对话上下文

## 对自建 Agent 记忆的启示

1. 晋升门要**可校准**：给三类样本（持久事实/噪音/一次性）打分，分数线落在类别间隙里
2. 召回次数 + 唯一查询数双门槛比单纯分数更抗操纵（一次热闹对话刷不高唯一查询数）
3. curated 层必须带预算上限（token 数 + 挤出比例），否则必然无限膨胀
4. 自动写回路径的置信度门槛应高于人工路径
5. 匹配热路径（影响每轮延迟）禁止模型调用；定时任务搭既有钩子的便车
