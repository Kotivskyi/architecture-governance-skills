---
title: Sharding
parent: "[Core Concepts](README.md)"
---

# Sharding

## TL;DR

Shard when one database can no longer hold the data or absorb the writes — **not before**. Choose a shard key with **high cardinality, even distribution, and alignment to your dominant query** so most requests hit a single shard. Hash + [consistent-hashing](consistent-hashing.md) is the safe default; range sharding invites time-based hot spots.

## When you need it

- Storage ceiling — Aurora maxes out around **256 TB**.
- Write throughput above what one primary sustains (~50K writes/s strains a single instance).
- Read throughput where replicas + caching are no longer enough.

## When you don't

- Before you've calculated the bottleneck.
- For small datasets that fit one box — replicas, caching, indexing are cheaper.
- When global queries dominate; sharding makes "top 10 globally" painful.

## Choosing the shard key

- **High cardinality** — not booleans, not enum-of-3.
- **Even distribution** — not country if 90% of users are in one country.
- **Query alignment** — "Most queries are user-centric, so I'd shard by user_id."

> "Your choice of shard key is often permanent and affects every query."

## Distribution strategies

| Strategy | How | Pros | Cons |
|---|---|---|---|
| **Range-based** | Ranges of values per shard | Great for range scans, multi-tenant | Uneven if access skews; time-range = hot shard for current writes |
| **Hash-based** | `shard = hash(key) % N` | Even distribution | `% N` reshuffles "almost every record" on resize — fix with [consistent-hashing](consistent-hashing.md) |
| **Directory-based** | Lookup table from key → shard | Maximum flexibility (move hot keys) | Every read pays a lookup; directory is a SPOF |

## Hot keys / hotspots

The "celebrity problem" — one key with 1000x normal traffic. Mitigations:

- Pin hot keys to dedicated shards.
- Compound shard keys: `hash(user_id + date)` to spread one user's writes.
- Dynamic split/merge ([DynamoDB partition splits](../technologies/dynamodb.md), MongoDB balancer, Vitess).
- See [scaling-writes](../patterns/scaling-writes.md#hot-key-mitigation).

## Cross-shard pain

- "Top 10 globally" with 64 shards = 64 fan-out queries. Cache the result or precompute.
- Avoid cross-shard transactions; use the **Saga pattern** (see [multi-step-processes](../patterns/multi-step-processes.md)) rather than two-phase commit ("slow and fragile").
- "Most applications can be designed to avoid cross-shard transactions entirely. If you find yourself constantly needing distributed transactions, you probably chose the wrong shard key."

## Numbers worth remembering

- Aurora ~256 TB ceiling
- ~50K writes/s as a single-instance pressure point
- "Start with 64 shards, which gives us room to grow"

## See also

- [consistent-hashing](consistent-hashing.md) — how to add/remove shards without remapping everything
- [scaling-writes](../patterns/scaling-writes.md) — sharding as one of four strategies
- [caching](caching.md) — same partitioning math applies
- [News Feed](../examples/social-feed.md) (replicated cache instead of sharded)
- [Ad Click Aggregator](../examples/ad-click-aggregator.md) (salted partition keys)
