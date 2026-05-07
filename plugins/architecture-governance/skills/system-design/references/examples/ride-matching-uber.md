---
title: Real-time Matching (Uber)
parent: "[Worked Examples](README.md)"
---

# Real-time Matching (Uber)

## Core challenge

~10M drivers × 1 update per ~5 s ≈ **2M writes/sec** of location updates, with strong-consistency matching (one driver, one ride) and a sub-minute matching SLA. Naive [DynamoDB](../technologies/dynamodb.md) writes for location alone would cost **>$200k/day**.

## Patterns used

- **[Redis](../technologies/redis.md) with native geohashing** (`GEOADD`/`GEOSEARCH`, 52-bit geohash in a sorted set) as the location store — in-memory speed, geo primitives, TTL.
- **Adaptive update frequency** on the client: fewer pings when stationary, more when moving fast — collapses the write rate at the source.
- **Distributed lock with TTL** on `driverId` for the 10-second acceptance window. Driver state (`available`, `outstanding_request`, `accepted`) lives in [Postgres](../technologies/postgresql.md) for ride lifecycle. See [dealing-with-contention](../patterns/dealing-with-contention.md).
- **[Kafka](../technologies/kafka.md)** for ride requests; commit offset *only* after a match is found, so failures replay.

## Key decisions

- **Accept Redis durability loss as cheap**: the worst case is rebuilding location state in 5 s — the next round of pings.
- **Strong consistency for matching, eventual for location.** They're different stores and different SLAs. See [cap-theorem](../concepts/cap-theorem.md).
- Don't use application-level (in-process) locks for the driver acceptance window — a crash strands the lock. Use Redis with TTL so the lock self-heals.
- **Don't write each location update to a durable DB.** Rejecting that path early is the load-bearing decision; everything else follows.

## Wrong turns to avoid

- Direct DB writes for every location ping (cost + latency).
- Vertical scaling as the answer to write volume.
- In-memory (per-process) locks for cross-instance concurrency.
- Treating the client as a dumb data emitter — adaptive update intervals are a major lever.

## Transferable lesson

**Push work toward the client and toward in-memory stores when durability isn't required.** When the truth is "where is X right now," persistence is overkill — a 5-second loss is a non-event. Use a **durable store for *decisions*** (matches, rides) and an **ephemeral one for *signals*** (positions).

## See also

- [scaling-writes](../patterns/scaling-writes.md) · [dealing-with-contention](../patterns/dealing-with-contention.md)
- [redis](../technologies/redis.md) · [kafka](../technologies/kafka.md) · [postgresql](../technologies/postgresql.md)
- [cross-cutting-lessons](../cross-cutting-lessons.md)
