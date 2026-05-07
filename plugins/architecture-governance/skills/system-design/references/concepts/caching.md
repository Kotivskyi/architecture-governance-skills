---
title: Caching
parent: "[Core Concepts](README.md)"
---

# Caching

## TL;DR

Caching trades freshness for latency and load. Default pattern: **cache-aside (lazy load)**. Don't cache everything — cache the **hot, expensive-to-recompute, slow-to-change** stuff. The default cache implementation is [Redis](../technologies/redis.md); for static and globally-popular content, a CDN.

## When you need it

- A real bottleneck (high QPS on a slow query, hot read path, expensive computation, third-party API rate limit).
- Repeated reads of the same key with tolerable staleness.
- Edge latency to far-away users (CDN).

## When you don't

- Rarely accessed data — wasted memory, no hit-rate gain.
- Data that changes faster than you can invalidate it.
- When a properly indexed [database query](db-indexing.md) is already fast enough.

> "Don't cache everything. Show you understand when caching is worth the complexity and when a well-indexed database is enough."

## Patterns

| Pattern | Reads | Writes | Default? |
|---|---|---|---|
| **Cache-aside** | App ↔ cache, miss → app reads DB and writes cache | App writes DB; invalidate cache | ✅ default |
| **Read-through** | App ↔ cache, cache fetches DB on miss | — | Common in CDNs |
| **Write-through** | Always fresh | App writes cache, cache writes DB synchronously | When freshness matters more than write latency |
| **Write-behind** | — | App writes cache only; cache flushes DB async | Fast writes; data loss risk |

## Eviction & TTL

- **LRU** — least recently used; safe default.
- **LFU** — least frequently used; good for stably popular data.
- **FIFO** — ignores access patterns; rarely the right call.
- **TTL** — must-have when data must eventually refresh; pair with LRU/LFU.

## Stampede protection

When a hot key expires, a flood of requests can hammer the DB rebuilding it ("thundering herd").

- **Single-flight / request coalescing** — only one request rebuilds; others wait.
- **Cache warming** — refresh popular keys proactively before TTL.
- **Jitter** — TTLs with randomization so keys don't all expire together.

## Trade-offs / pitfalls

- Stale data — invalidate on writes, use short TTLs, or accept eventual consistency, but pick deliberately.
- Hot keys — see [sharding](sharding.md#hot-keys-hotspots) for the mitigation playbook.
- Cache outage cascading to the DB — use circuit breakers.
- Caching writes you can't reproduce — write-behind without a durable buffer can lose data on crash.

## Numbers worth remembering

- Postgres user-profile read ~50 ms vs Redis ~1 ms → **50x latency improvement**.
- Without a CDN: 250–300 ms per request. With a CDN: 20–40 ms.

## See also

- [scaling-reads](../patterns/scaling-reads.md) · [realtime-updates](../patterns/realtime-updates.md)
- [redis](../technologies/redis.md) · [elasticsearch](../technologies/elasticsearch.md)
- [Sharding](sharding.md) (cache topology mirrors access distribution)
- [Worked example: News Feed](../examples/social-feed.md) (replicated vs sharded cache)
