---
title: worker-hibernation 设计精读
summary: Worker Hibernation 设计文档精读： Phase 1 warm images（profile-level 配置/scrub boundary/checkpoint create/fork/retention）、Phase 2 per-session snapshots（SDK 扩展/worker_environment_snapshots 表）、Phase 3 dormant leases（gated/backend-specific）
status: 有效
type: 报告
updated: 2026-08-29
---

# worker-hibernation 设计精读

## 概览

`docs/plan/worker-hibernation.md`（343 行）是 OpenClaw 的 Worker Hibernation 设计文档，记录了如何为 cloud worker 提供 warm start 能力，降低 idle cost 和 dispatch latency。核心是 Phase 1 warm images（基于 Crabbox checkpoint）、Phase 2 per-session snapshots、Phase 3 dormant leases。

## 问题定义

### 当前行为

Cloud worker placements 是 all-or-nothing：
- Session 运行时，Gateway heartbeats lease，机器持续计费
- Session 停止（explicit stop/archive/move/failure），teardown 销毁环境
- 下次 dispatch 总是 provision 全新机器（environment id 包含 placement generation，所以每次都是新的）

### Cold path 成本

1. `crabbox warmup` allocation（5m + 20m envelope）
2. Profile `setup`（Node.js install，15m budget）
3. Node enrollment（npx  fetching full `openclaw` package）
4. Gateway bundle push（~240 MB）
5. Workspace sync

## 设计方案

### 三阶段

| Phase | 名称 | 状态 | 核心变更 |
|-------|------|------|----------|
| 1 | Profile warm images | Implemented | Plugin-only，opt-in `settings.warmImage` |
| 2 | Per-session hibernation | Gated | SDK + additive store |
| 3 | Dormant leases | Reserved | Backend-specific（PausableBackend） |

### Phase 1 — Profile Warm Images

#### Capture（at teardown）

```
destroy()
  ├─ 1. Scrub：停止 node child，移除 $HOME/.openclaw/cloud-workers/（node identity、device token、bundles、workspaces）
  ├─ 2. crabbox checkpoint create --id <lease> --mode native --wait=false
  └─ 3. 记录 checkpoint id 为 pending
```

**Scrub boundary**：
- 移除：`~/.openclaw/cloud-workers/`（所有 OpenClaw 身份/工作区）
- 保留：OS + setup results（Node.js）、npm/npx caches、Codex platform binary cache
- 安全： captured image 不含 node identity、device token、bundles、workspace bytes

**设计要点**：
- Capture failure never fails teardown
- Backends where native capture needs source alive： bounded wait 或 skip capture
- 180s budget for capture phases（60s  starving under coordinator latency）

#### Restore（at provision）

```
provision()
  ├─ 1. 查找 profile 的 image record
  ├─ 2. 验证 checkpoint 可用性（checkpoint inspect --verify --json）
  ├─ 3. Fork with fixed lease id（替代 warmup）
  ├─ 4. Setup 仍然运行（idempotent，command -v guards）
  ├─ 5. Enrollment 仍然运行 fresh（new lease id → new state dir）
  └─ 6. 从 warm npm cache 解析 openclaw 包（而非 registry）
```

**Fallback**： fork failure → cold warmup path（never dead-end dispatch）

#### Image Key 和 Staleness

```typescript
const imageKey = hash(backend provider + profile setup + sorted setupEnv names + desktop + exact machine class);
```

- Exact-class matching（保守决策）
- Key change（edited setup/backend switch/machine class）→ miss record → cold provision
- Stale image ages out

#### Storage

- Plugin KV in shared state DB（no new tables）
- One record per image key： checkpoint id、provider resource id、state（pending/available）、timestamps
- Crabbox local checkpoint metadata 是 fork-time authority
- Single-flight capture per key via compare-and-set

#### Retention/GC

- On provision and destroy： opportunistically delete superseded images and images unused for 14 days
- Verify-orphaned records 被 dropped
- Provider-side leaks 被 Crabbox's own `checkpoint prune` 控制

#### Config

```typescript
settings.warmImage: true  // opt-in
```

- No core config schema change（provider-owned settings）
- Off by default（operator spend/trust decision）
- Named enablement path： Cloud workers docs + config example + doctor/log hint

### Phase 2 — Per-Session Hibernation

#### 需求

Phase 1 让 box warm，但 reconciled workspace 仍需要 re-sync。Phase 2 捕获 machine at reclaim **without** workspace scrub（identity still scrubbed），keyed to session。

#### 设计

- `WorkerProvider` gains optional capability pair： `snapshot?(lease, opts)` / provision `options.restoreFrom`
- One additive table： `worker_environment_snapshots`
- `reclaimed-placement-redispatch` passes session's snapshot ref into dispatch
- GC by session deletion、retention window、superseded-capture pruning

**设计要点**：
- Additive-at-same-version（但 flagged 因为 persistent-store surface）
- Phase 2 只在 phase 1 telemetry shows session redispatch is frequent 时启动

### Phase 3 — Dormant Leases

- Reuse `dormant` lease status + lifecycle hold branch
- Map genuinely parked lease to `dormant` instead of `destroyed`
- Requires environment state-machine and schema discussion

**Gated on**： a proven backend with genuinely cheap sleep（Crabbox `PausableBackend` on big-cloud， Daytona/Modal auto-stop）

## 验证计划

### Unit

- image-key hashing
- KV single-flight
- fork-vs-warmup selection
- fallback on fork failure
- GC eligibility

### Live（mandatory）

- cold dispatch → stop → warm dispatch on real AWS profile
- assert fork path taken、enrollment succeeded、timings recorded
- stale-image dispatch proving cold fallback
- Hetzner if coordinator checkpoint support verifies

### Upstream

- Crabbox PR for fixed-ID fork + `--json`

## 关键设计决策

1. **Fixed-ID fork**： OpenClaw 的 replay-safe provisioning 需要 deterministic lease id
2. **`--json` on checkpoint create/fork**： plugin 结构化解析而非 scraping
3. **180s capture budget**： 解决 coordinator latency 下的 starvation
4. **Scrub boundary**： `~/.openclaw/cloud-workers/` 完全移除，其他保留
5. **Default-off**： 运营商存储成本和信任决策

## 可二次开发性

**中**。Worker Hibernation 主要是 Crabbox plugin 的扩展：

### 扩展点
1. **新增 backend**： 在 Crabbox 实现 `PausableBackend`
2. **自定义 scrub**： 修改 scrub boundary
3. **自定义 retention**： 修改 GC 策略

### 限制
- 强依赖 Crabbox checkpoint API
- Phase 2 需要 additive DB schema
- Phase 3 需要 environment state-machine 变更
