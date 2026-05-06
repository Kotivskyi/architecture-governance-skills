---
title: Social Feed (Facebook News Feed)
parent: "[Worked Examples](README.md)"
---

# Social Feed (Facebook News Feed)

## Core challenge

Read-heavy at extreme scale (2B users, sub-500 ms feed render, 1-minute staleness acceptable) with the **celebrity fan-out problem**: writing a single Bieber post to 90M+ feeds is unworkable.

## Patterns used

- **Hybrid fan-out**, decided per-account: precompute (push) feeds for normal users; flag celebrity follows so their posts merge into the reader's feed at read time.
- **Precomputed feed table** of ~200 post IDs/user × 10 B ≈ 2 KB/user × 2B users ≈ **4 TB total** — small enough to live cheaply in [DynamoDB](../technologies/dynamodb.md).
- **Replicated cache, not sharded**, for hot posts. A sharded cache keyed by post ID concentrates a viral post on one shard; replication spreads load across instances and a load balancer. See [caching](../concepts/caching.md) and [sharding](../concepts/sharding.md).
- SQS workers behind the post-write path do the fan-out asynchronously, eating the latency budget. See [long-running-tasks](../patterns/long-running-tasks.md).

## Key decisions

- **Push for the long tail, pull for celebrities.** Pure push dies on celebrities; pure pull dies on power-followers.
- Reverse-chronological only in the model; ranking is a separate, bolt-on concern. **Cursor (timestamp) pagination, not offset.**
- Don't promise deep pagination — real users don't go 50 pages back, and supporting it is expensive.
- Skip graph DBs ("how do you scale Neo4j?"). DynamoDB with a GSI on the Follows table is enough.

## Wrong turns to avoid

- Synchronously fanning out a celebrity post from the Post Service.
- Sharding the hot-post cache by post ID (uneven load, hot shard).
- Reaching for Neo4j because the data "is a graph."

## Transferable lesson

When write amplification varies wildly across entities, **make the fan-out strategy a per-entity decision**, not a global one. And when caching, **replicate hot keys, shard cold ones** — the access distribution dictates the topology.

## See also

- [scaling-reads](../patterns/scaling-reads.md) · [scaling-writes](../patterns/scaling-writes.md) · [long-running-tasks](../patterns/long-running-tasks.md)
- [caching](../concepts/caching.md) · [sharding](../concepts/sharding.md) · [data-modeling](../concepts/data-modeling.md)
- [dynamodb](../technologies/dynamodb.md) · [redis](../technologies/redis.md)
