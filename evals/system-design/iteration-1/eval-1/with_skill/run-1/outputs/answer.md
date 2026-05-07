# `GET /products/{id}` — getting p99 under 10 ms

## Short answer

**Don't reach for Redis yet.** A PK lookup at 5K req/s shouldn't cost 80 ms — Postgres on a healthy box does that in 1–3 ms. 80 ms p99 means something else is wrong. Diagnose the real cause first; cache only if the simpler fixes don't get you to <10 ms.

The escalation ladder for read-heavy workloads is **index → denormalize → replicas → cache → CDN**. The skill is explicit: "Caches/queues/shards added without a measured bottleneck" is an anti-pattern, and "Don't cache everything before identifying hot paths is a textbook anti-pattern."

## Why 80 ms p99 on a PK lookup is suspicious

A PK lookup hits a B-tree index — it's the cheapest query Postgres can run. If the row is in `shared_buffers` it's microseconds of CPU; even a cold buffer hit on SSD is sub-millisecond. 80 ms p99 on a single-row lookup is almost never the query itself. Likely culprits, in order:

1. **Connection acquisition / pool exhaustion.** 5K req/s through a pool that's too small (or no PgBouncer in front) means requests queue. p50 looks fine, p99 spikes when the pool saturates. Check `pg_stat_activity`, wait events, and your app-side pool metrics.
2. **TLS handshake / connection setup per request.** If the API isn't reusing connections, every request pays handshake cost.
3. **Network RTT.** API → DB across an AZ boundary or a NAT/proxy adds 1–10 ms baseline; through a misconfigured load balancer, much more.
4. **Noisy neighbor / I/O on the instance.** Autovacuum, a backup job, a replication burst, MVCC bloat from long transactions. Check `pg_stat_io` and `pg_stat_statements`.
5. **The query isn't actually a PK lookup.** ORM serialization, an N+1 join the framework added, or `SELECT *` on a row with large TOASTed columns (long text/JSONB) that need decompression. Run `EXPLAIN (ANALYZE, BUFFERS)` on the actual query the API issues, not the one you think it issues.
6. **Cold-page reads.** If the hot product set doesn't fit in `shared_buffers`, p99 is dominated by SSD reads. Bumping `shared_buffers` and warming the cache may be enough.

This is a 30-minute investigation, not a week-long redesign. Pull `pg_stat_statements` and check the p99 of the query in the DB versus p99 measured at the API. If the gap is large, the DB isn't your problem.

## What to try, in order

1. **Profile.** `EXPLAIN (ANALYZE, BUFFERS)` the exact query. Compare DB-side p99 to API-side p99. Check pool wait time. This decides everything else.
2. **Fix the pool / connection layer.** PgBouncer in transaction mode, sized to ~2× CPU cores on the DB. This alone often takes p99 from tens of ms to low-single-digit.
3. **Right-size the row.** `SELECT` only the columns the endpoint returns. If `products` has fat JSONB or large text and the API only needs a dozen fields, cutting TOAST reads can be a big win.
4. **Make sure the working set fits in RAM.** If `products` is, say, 5 GB and the box has 32 GB, it should already be hot. If it's 500 GB on a 16 GB box, you're I/O-bound — bigger instance or cache.
5. **Add a read replica** if the primary is CPU-saturated. ~95% of traffic on one endpoint is a textbook read-replica case. Caveat: replication lag, so route writes and read-after-write reads to the primary.
6. **Then, if still >10 ms p99, add Redis.** Cache-aside, key `product:{id}`, value the serialized response, TTL 5–15 min with jitter, invalidate on write. Postgres ~50 ms → Redis ~1 ms is the standard 50× win the skill cites; in your case it'd be ~80 ms → ~1–2 ms (network + serialization).

## When Redis *is* the right answer here

If after the diagnosis above the DB-side query genuinely is the bottleneck — e.g., the working set doesn't fit in RAM, the row payload is large and not trimmable, or you need to absorb traffic spikes without scaling DB hardware — then yes, cache-aside Redis in front is the standard play and it will get you well under 10 ms. Specifics if you go that route:

- **Pattern:** cache-aside (lazy load). App reads Redis → on miss, reads PG, writes Redis with TTL.
- **Key:** `product:v1:{id}` (version prefix so you can flush a generation cleanly).
- **Value:** the serialized API response, not the raw row — so cache hits skip serialization too.
- **TTL:** 5–15 min with **jitter** (±20%) to prevent synchronized expiry.
- **Invalidation:** on product write, `DEL product:v1:{id}`. Accept brief staleness between write and delete; if not acceptable, write-through.
- **Stampede protection:** single-flight (one request rebuilds, others wait) or background refresh on popular keys. At 5K req/s with skew, an expiring hot key without protection will hammer PG.
- **Capacity:** even 10M products × ~4 KB serialized = ~40 GB — fits one mid-size Redis node easily; cluster only if working-set size or per-node QPS demands it.
- **Failure mode:** Redis outage must not cascade. Circuit-break to PG, but cap concurrency so you don't take PG down with the herd.

## Bottom line

Redis in front of PG is a fine, common pattern and it will hit your latency target. But for a primary-key read at 5K req/s, **80 ms p99 means the DB isn't tuned, the pool is starved, or the query isn't what you think it is.** Spend an afternoon profiling before adding a new system to operate. If after fixing pooling, payload, and instance sizing you're still over budget, then Redis cache-aside is the right next step.
