---
title: Data Modeling
parent: "[Core Concepts](README.md)"
---

# Data Modeling

## TL;DR

"Most of the time, the right answer is a relational database. It's the default unless your requirements clearly signal a specialized model." Pick the store using three levers: **data volume, access patterns, consistency requirements** — with **access patterns** the most decisive. Start normalized, denormalize only when reads demand it, and shard by the primary access pattern.

## Database picker

| Need | Pick | Why |
|---|---|---|
| Complex queries, joins, ACID, strong consistency | Relational ([Postgres](../technologies/postgresql.md)) | The default; scale via read replicas, sharding, caching |
| Schema changes frequently or deeply nested data | Document store | Avoids many joins |
| Caching, sessions, single-id lookup, high writes | Key-value ([redis](../technologies/redis.md), [dynamodb](../technologies/dynamodb.md)) | Simple shape, fast access |
| Enormous write volumes, time-series, analytics | Wide-column ([cassandra](../technologies/cassandra.md)) | LSM writes scale linearly |
| True graph traversals as the core query | Graph DB | Rare in practice — "even Facebook models their social graph with MySQL" |

## When NOT to reach for exotic stores

> "Choosing exotic databases to 'show off' instead of matching requirements" is a flagged pitfall.

- Graph DB for a social network — unnecessary unless deep traversals dominate.
- Heavy denormalization without a caching strategy — update fan-out for nothing.
- Multi-table joins on the hot path of a write-heavy system.

## Normalization vs denormalization

- **Normalize first** — each fact lives in exactly one place; updates are cheap and consistent.
- **Denormalize selectively** when reads dominate (timelines, search results, analytics, event logs).
- Best practice: keep the source of truth normalized; put a denormalized projection in a [cache](caching.md) in front, or in a search index ([elasticsearch](../technologies/elasticsearch.md)).

## Schema for read- vs write-heavy

- **Read-heavy:** composite indexes aligned to your top queries (e.g. `(user_id, created_at)`), denormalized projections, pre-computed aggregates, cache layer. See [scaling-reads](../patterns/scaling-reads.md).
- **Write-heavy:** avoid time-range sharding — "all current writes hit the same shard, creating a hot shard." Shard by primary access pattern, normalize to minimize multi-table updates, and at extreme scale consider dropping FK constraints in the DB and enforcing integrity in the app. See [scaling-writes](../patterns/scaling-writes.md).

## Indexing

Index the queries that actually exist. `GET /users/{id}/posts` implies an index on `posts.user_id`; chronological feeds imply an index on `posts.created_at`. See [db-indexing](db-indexing.md).

## Trade-offs / pitfalls

- "Your choice of [shard key](sharding.md) is often permanent and affects every query." Choose with the dominant access pattern in mind.
- Over-denormalizing without a way to keep duplicates in sync.
- Treating "NoSQL" as a single thing — the four flavors solve different problems.

## See also

- [caching](caching.md) · [sharding](sharding.md) · [db-indexing](db-indexing.md) · [cap-theorem](cap-theorem.md)
- [scaling-reads](../patterns/scaling-reads.md) · [scaling-writes](../patterns/scaling-writes.md)
- [Postgres](../technologies/postgresql.md) · [Cassandra](../technologies/cassandra.md) · [DynamoDB](../technologies/dynamodb.md)
