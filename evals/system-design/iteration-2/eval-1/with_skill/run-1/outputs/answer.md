# `GET /products/{id}` — 80 ms p99 → < 10 ms p99

## Short answer

**Don't put Redis in front yet.** First diagnose why a primary-key lookup on Postgres is 80 ms p99 — that's an order of magnitude slower than it should be, and almost certainly fixable inside Postgres. If you cache around a misconfigured DB, you ship a fragile 99% solution and inherit cache-invalidation forever.

The skill's read-scaling ladder (`patterns/scaling-reads.md`) is explicit about the order: **optimize within the DB → scale horizontally → external cache**. Skipping straight to Redis is the textbook anti-pattern flagged in the skill ("caches added without a measured bottleneck").

## Why 80 ms p99 on a PK lookup is suspicious

A B-tree primary-key lookup on a warm Postgres instance is normally **sub-millisecond** server-side; even with network round-trip you should see single-digit ms p99. 80 ms p99 on a PK fetch at only 5K req/s means something other than the index lookup is dominating. Likely culprits, in rough probability order:

1. **Connection / pool saturation.** No PgBouncer, or pool exhausted at peak. Each new backend costs ~1–3 ms; queueing on a full pool stretches the tail. The skill calls this out (`technologies/postgresql.md`: "use PgBouncer at scale; raw connection pool is expensive").
2. **MVCC bloat / autovacuum lag.** Long-running transactions or under-tuned autovacuum leave dead tuples; the planner walks more pages than it should. Also flagged in `technologies/postgresql.md`.
3. **Cold cache / undersized `shared_buffers`.** Hot product rows aren't pinned in the buffer cache, so each "PK lookup" is actually one or more SSD reads (~0.1 ms each, but with queueing adds up).
4. **TOAST / wide rows.** If the products row carries a big `description` / JSONB / images blob, you're detoasting on every read. Project the hot columns; move blobs out.
5. **Network / TLS / app-side ORM overhead.** N+1 from the ORM, a serializer materializing extras, or a far AZ from the DB. Measure server-side `pg_stat_statements` p99 vs end-to-end p99 — the gap localizes the cost.

5K req/s of PK reads is **not** a lot for Postgres. A single modern primary should serve this with the working set in `shared_buffers` and not break a sweat.

## What to do, in order

### Step 1 — measure (mandatory before any infra change)

- `pg_stat_statements` for this query: mean, p99, calls, rows, shared_blks_hit vs shared_blks_read (cache hit ratio).
- `EXPLAIN (ANALYZE, BUFFERS)` on a representative key. Confirm Index Scan / Index Only Scan, all `Buffers: shared hit`, no `read`.
- Pool metrics (PgBouncer / app pool): wait time, active vs idle, queue depth at peak.
- Split the 80 ms: app → LB → pool → PG → return. Where does it actually live?

If the server-side query is already <2 ms and the 80 ms is queueing/network/serialization, **Redis won't fix it** — you'll just queue on a different thing.

### Step 2 — fix inside Postgres (the simpler answer)

Most or all of these will get you to < 10 ms p99 on their own at 5K req/s:

- **PgBouncer in transaction pooling mode** in front of Postgres. Single biggest p99 win when the pool is the bottleneck.
- **Bump `shared_buffers`** so the working set fits. 1B-product table at 500 B/row ≈ 500 GB; but the **hot set** is much smaller — Zipfian access means a few GB of buffer cache covers >99% of reads. Aim for 100% buffer-cache hit on this query.
- **Right-size the row.** `SELECT` only the columns the API returns; ensure no implicit detoasting. Consider a covering index `(id) INCLUDE (name, price, sku, …)` so the hot path is index-only and never touches the heap.
- **Tune autovacuum** on the products table; verify no MVCC bloat.
- **Co-locate** the API and DB in the same AZ; use TCP keep-alive; enable prepared statements.

This is "scale within the DB" from `patterns/scaling-reads.md` step 1. Cheap, reversible, no new moving parts.

### Step 3 — only if step 2 isn't enough

In order:

- **Postgres read replicas.** PK reads are perfectly safe on replicas; tolerate ~ms replication lag. This is step 2 of the ladder.
- **Then** Redis cache-aside in front. Cache-aside, key = `product:{id}`, TTL 60–300 s, invalidate on write (writes are rare for a product catalog, so invalidation is tractable). Expect ~1 ms hit latency vs ~50 ms uncached — the 50× number from `concepts/caching.md`.

## When Redis *is* actually the right call here

Put Redis in only if, after step 2, you can show:

- Postgres p99 floor on this query is still > 10 ms despite buffer-cache hits, or
- You need to absorb a future 10–100× traffic spike without scaling DB hardware, or
- Read traffic genuinely outgrows what a primary + a couple of replicas can serve.

If you do add Redis: cache-aside, deliberate TTL + invalidate-on-write, plan for **stampede** (single-flight + jitter — `concepts/caching.md`), and don't shard by `product_id` if there's a celebrity product (replicate hot keys, shard cold ones — the cross-cutting lesson from the skill).

## Bottom line

The simpler answer is almost certainly **PgBouncer + buffer-cache tuning + a slimmer row projection**, not Redis. 80 ms p99 on a PK lookup at 5K req/s is a diagnosis problem, not a capacity problem. Spend a day on `pg_stat_statements` and `EXPLAIN (ANALYZE, BUFFERS)` before you spend a quarter on a cache layer.

Numbers to anchor on (`reference/numbers-to-know.md`):
- RAM ~100 ns, SSD random ~0.1 ms, Redis ~1 ms, Postgres warm PK ~0.5–2 ms — 80 ms is off-distribution and means something is wrong.
- 5K req/s is well within a single Postgres primary's comfort zone for PK reads.
