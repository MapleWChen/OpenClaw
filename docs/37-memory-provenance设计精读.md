---
title: memory-provenance 设计精读
summary: Memory Provenance 设计文档精读： admission policy（排除特定来源会话）、entry origins（血缘记录）、forgotten sessions（墓碑机制）、memory forget 命令（6 步清除流程）
status: 有效
type: 报告
updated: 2026-08-29
---

# memory-provenance 设计精读

## 概览

`docs/plan/memory-provenance.md`（235 行）是 OpenClaw Memory Provenance 设计文档，记录了如何为记忆系统添加血缘溯源和选择性删除能力。核心解决两个企业级需求： Admission（按来源排除会话）和 Deletion（按会话/人员/来源类删除记忆）。

## 问题定义

### 当前限制

1. **Admission**： 无法按策略排除特定来源（如 email connector、特定 channel）的记忆写入
2. **Deletion**： 无法执行"purge every memory derived from X"（X = session/person/source class）

### 根本原因

- Session ID 在每次 memory write 时可用，但从未作为可查询事实记录
- Dreaming（记忆合并）跨 session 合并条目，形成 DAG 血缘
- 合并后无法从 memory text 确定性回溯到 source sessions

## 设计不变性

1. **血缘在写入时记录**： 在 per-agent SQLite DB 中记录，不在 read path 做 prose parsing
2. **血缘在合并时保留**： merged entry 的 origin set = parents' origin sets 的并集
3. **删除是整条目级**： 任何 origin 在 purge set 中的 entry 被完全删除，不做 LLM-mediated rewriting
4. **Purge 扫描所有派生制品**： memory files、index chunks（FTS + vec + recall metadata）、session-corpus lines、short-term recall state、dreaming backups
5. **Forgetting 记录持久墓碑**： 后续 dreaming ingestion、backfill、indexing 都 honor 墓碑

## Admission Policy

### 配置

```jsonc
"memoryPolicy": {
  "excludeSessions": {
    "hookExternalContentSources": ["gmail"],
    "channels": ["email"],
    "chatTypes": []
  }
}
```

### 执行点

```typescript
// extensions/memory-core/src/session-ingestion.ts
scanSessionIngestionSource() {
  // 检查 session_windows.hook_external_content_source
  // 检查 session_windows.channel
  // 检查 chat type
}
```

**设计要点**：
- 排除的 session 在 ingestion state 中记录为 `excluded`
- 永远不会扫描到 corpus、candidates、consolidation、promotion
- Forgotten sessions 无论 policy 如何都被排除
- 只限制 pipeline ingestion，不限制 agent 在 excluded session 中的直接文件编辑

## Entry Origins Schema

### 新表

```sql
CREATE TABLE IF NOT EXISTS memory_entry_origins (
  entry_key TEXT NOT NULL,
  agent_id TEXT NOT NULL,
  session_id TEXT NOT NULL,
  session_key TEXT,
  origin_class TEXT NOT NULL CHECK (origin_class IN ('owner','agent','untrusted','system')),
  observed_at INTEGER NOT NULL,
  PRIMARY KEY (entry_key, agent_id, session_id)
);

CREATE TABLE IF NOT EXISTS memory_session_tombstones (
  session_id TEXT NOT NULL PRIMARY KEY,
  agent_id TEXT NOT NULL,
  reason TEXT NOT NULL,
  created_at INTEGER NOT NULL
) STRICT;
```

### 写入点

- **Ingestion → corpus**： 记录 `(claimHash, agentId, sessionId)`
- **Consolidation**： LLM 返回 `{candidateKey, action: added|merged|superseded, resultEntry, priorEntries}`
  - `merged`： union parents' origin rows
  - `superseded`： re-key
  - `added`： insert fresh rows
- Origin rows for keys no longer referenced 被 prune

## memory forget 命令

### CLI Surface

```
openclaw memory forget --session <id-or-key> [...]
openclaw memory forget --hook-source gmail [--since <date>]
openclaw memory forget --participant <actor-id> [--dry-run] [--json]
```

### 6 步清除流程

```
1. Session-corpus files
   - 识别匹配 purged sessions 的行
   - 重写 corpus files（移除这些行）
   
2. Origin join → entry keys
   - 从 memory files 删除匹配 entries
   - 删除包含 exact purged corpus snippet 的其他 memory-file 行
   - 报告为 artifacts.memoryLines
   
3. Index
   - 删除移除内容的 chunks（cascade：recall metadata、provenance、FTS、vec）
   - 清除 stale internal narrative/cron/heartbeat transcript debris
   - 删除 fully removed files 的 memory_index_sources rows
   - bump revision
   
4. Plugin state
   - purge short-term-recall snippets
   - purge seen-hash scopes
   - purge dreaming-memory-backups 中的匹配 entries 和 exact snippets
   
5. Origins and tombstones
   - 删除 purged sessions 的 origin rows
   - 报告 origin set 变为 empty 的 entries vs. mixed-lineage entries
   - 记录 tombstone（reason: forgotten）
   
6. Curated writes
   - 报告 agent-written memory files（write observer 或 transcript mutation tool calls）
   - 不修改文件内容（file-level provenance 无法识别 affected entries）
```

### Dry-run

`--dry-run` 打印完整报告但不写入。

### 关键设计

- **Mixed-lineage entries 整条目删除**： 不做"subtract one source" rewriting
- **Idempotent**： 重复 purge 安全
- **Forgotten sessions 不会复活**： tombstone 阻止 dreaming、backfill、indexing 重新纳入

## 可二次开发性

**中**。Memory Provenance 是核心记忆系统的扩展：

### 扩展点
1. **新增 admission 条件**： 在 `scanSessionIngestionSource` 添加新条件
2. **新增 origin_class**： 在 CHECK constraint 中添加新值
3. **自定义 purge 步骤**： 在 6 步流程中添加新清理步骤

### 限制
- 需要修改 SQLite schema（additive）
- 需要修改 dreaming 和 consolidation 代码
- 删除逻辑是硬编码的 6 步流程
