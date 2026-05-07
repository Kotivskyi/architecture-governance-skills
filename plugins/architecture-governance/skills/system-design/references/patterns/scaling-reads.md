---
title: Scaling Reads
parent: "[Patterns](README.md)"
status: preview-summary
---

# Scaling Reads

## TL;DR

Read traffic outgrows a single primary. Read:write ratios "start at 10:1 but often reach 100:1 or higher." (Instagram example: a single feed render = 100+ reads.) Apply the **three-tier ladder** in order — don't skip to caching before optimizing the DB.

## Three-tier escalation

### 1. Optimize within the DB

- **[Indexing](../concepts/db-indexing.md)** — composite indexes aligned to the top queries.
- **Hardware upgrades** — bigger instance, faster disks.
- **Denormalization** — collapse joins on hot paths. See [data-modeling](../concepts/data-modeling.md).

### 2. Scale horizontally

- **Read replicas** — distribute read load; tolerate replication lag.
- **[Sharding](../concepts/sharding.md)** — when storage or write throughput, not just reads, is the ceiling.

### 3. External caching

- **App-level cache** — Redis ([redis](../technologies/redis.md)) in [cache-aside](../concepts/caching.md) mode.
- **CDN / edge cache** — for static and cacheable dynamic content.

## Use when

- Read-heavy access patterns and **measurable** hot paths.
- The latency budget can't tolerate the current DB query times even with indexing.

## Don't use when

- You haven't profiled. Caching everything before identifying hot paths is a textbook anti-pattern.
- The data "changes on every request" — caching adds complexity for no hit-rate.

## Watch for

- **Cache invalidation** — pick a deliberate strategy.
- **Replication lag** — your `read-after-write` may hit a stale replica.
- **Hot keys** — see [sharding](../concepts/sharding.md#hot-keys-hotspots) and [News Feed](../examples/social-feed.md) (replicate hot keys, shard cold ones).
- **Cache stampede** — single-flight, jitter, cache warming. See [caching](../concepts/caching.md#stampede-protection).
- **Concurrent cache rebuilds** — request coalescing.

## Numbers worth remembering

- Postgres ~50 ms vs Redis ~1 ms = **50x latency improvement**.
- CDN: 250–300 ms uncached → 20–40 ms cached.
- Read:write 10:1 → 100:1 typical.

## See also

- [caching](../concepts/caching.md) · [sharding](../concepts/sharding.md) · [db-indexing](../concepts/db-indexing.md)
- [redis](../technologies/redis.md) · [elasticsearch](../technologies/elasticsearch.md)
- [social-feed](../examples/social-feed.md) · [url-shortener-bitly](../examples/url-shortener-bitly.md)
