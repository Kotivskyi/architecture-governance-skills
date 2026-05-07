# GET /products/{id}: cutting p99 from 80 ms to <10 ms

## TL;DR

**Don't add Redis yet.** A PK lookup hitting 80 ms p99 in Postgres at 5K req/s is almost certainly a config / connection-path problem, not a "database isn't fast enough" problem. Fix Postgres first; you'll likely land under 10 ms with no new infrastructure. If you still need to shave more, add an **in-process LRU cache in the API** before reaching for Redis.

A single Postgres node on decent hardware does PK lookups in **0.2-1 ms** server-side. 80 ms means ~99% of the latency is somewhere else.

---

## Why Redis is the wrong first move here

- It adds a network hop (~0.3-1 ms intra-AZ on its own), a new failure mode, cache-invalidation complexity, and an on-call surface.
- It hides the real problem. If Postgres is doing 80 ms on a PK lookup, something is misconfigured — and that something will bite you again on the next endpoint.
- Redis in front of a hot endpoint with 95% read traffic *is* a reasonable end state, but only after you've ruled out the cheap wins. Otherwise you're paying ops cost to mask a 2-line config fix.

---

## What's actually causing the 80 ms — investigate in this order

1. **Connection acquisition / pool exhaustion.** Most common cause of "fast query, slow endpoint."
   - Check: is the API opening a new Postgres connection per request? TLS + auth handshake alone is 5-30 ms.
   - Fix: PgBouncer in transaction-pooling mode, or a properly sized in-app pool (pgx, HikariCP, etc.). Target: connection acquisition < 1 ms p99.
   - Signal you're here: `pg_stat_activity` shows churn; p99 latency drops sharply when traffic dips.

2. **Cold buffer cache / undersized `shared_buffers`.** If the working set doesn't fit in RAM, you're hitting disk.
   - Check: `pg_stat_database.blks_hit / (blks_hit + blks_read)` should be > 99%.
   - Fix: bump `shared_buffers` to ~25% of RAM; ensure the products table + PK index fit. For a typical product table this is megabytes, not gigabytes.

3. **Network path / cross-AZ / cross-region hops.** A single cross-region round trip is 30-80 ms.
   - Check: where's the API vs. the DB? Same AZ? Same VPC?
   - Fix: co-locate. This alone can take you from 80 ms to <5 ms.

4. **Query plan / ORM weirdness.** "PK lookup" sometimes isn't.
   - Check: `EXPLAIN (ANALYZE, BUFFERS)` on the actual query the ORM emits. Watch for: extra joins, `SELECT *` pulling TOAST'd columns, missing prepared-statement reuse, implicit casts defeating the index.
   - Fix: prepared statements, explicit column list, drop incidental joins.

5. **Lock / vacuum contention, autovacuum starvation, replica lag** if reads go to a replica.

If after (1)-(4) you're not under 10 ms p99, then escalate.

---

## If Postgres is genuinely tuned and you still need <10 ms

Layer the cheapest thing that works:

### Tier 1: in-process cache in the API (do this before Redis)

- An LRU keyed by product ID in each API instance. Even 10K entries covers the long tail; the head is tiny.
- TTL of 30-60 s, or event-driven invalidation if you have a CDC/outbox stream.
- **Latency: ~microseconds. No new infra. No network hop.**
- Caveat: stale reads up to TTL across instances. For a product catalog this is almost always fine — confirm with product.

This typically gets a 95%-read endpoint to 99%+ hit rate and sub-millisecond p99 on hits.

### Tier 2: Redis (only if Tier 1 isn't enough)

Reasons you'd actually need Redis here:
- You can't tolerate the per-instance memory cost (you have hundreds of API pods, or product objects are large).
- You need consistent invalidation across instances and don't have a good event stream.
- You're behind a CDN/edge and need a shared warm cache for cache-miss requests.

If you go this route:
- Look-aside (cache-aside) pattern, not write-through. Simpler, fewer failure modes.
- TTL + explicit invalidation on product writes (publish from the write path).
- Single-flight / request coalescing on miss to avoid thundering herds on hot keys.
- Stampede protection: jittered TTLs, optionally probabilistic early expiration.
- Co-locate Redis with the API (same AZ). Budget ~0.3-0.8 ms per GET on hit.
- Treat Redis as a soft dependency: on Redis failure, fall through to Postgres, don't 5xx.

### Tier 3 (probably not needed): edge / CDN cache

If the product payload is truly public and immutable-ish, a CDN with a short TTL on `GET /products/{id}` can serve the request without ever hitting your origin. This is the biggest latency win available, but it requires that the response not depend on auth/user context. Worth considering only if that constraint holds.

---

## Recommendation

1. **This week:** profile the request. Get a flame graph or distributed trace and split the 80 ms into (connection acquire) + (network) + (Postgres exec) + (serialization). Whichever is biggest, fix that. Bet: it's connection handling or cross-AZ network.
2. **If still >10 ms:** add an in-process LRU in the API with a short TTL. Done.
3. **Only if that's insufficient:** introduce Redis as a look-aside cache with proper invalidation and stampede protection.

Skipping straight to Redis would "work" but you'd be paying ops complexity to paper over a Postgres misconfiguration, and your next hot endpoint will hit the same wall.
