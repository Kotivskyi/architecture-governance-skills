---
title: Real-time Aggregation (Ad Click Aggregator)
parent: "[Worked Examples](README.md)"
---

# Real-time Aggregation (Ad Click Aggregator)

## Core challenge

10M active ads, ~100M clicks/day (avg ~1k/sec, peak **~10k/sec**), 100-byte events, sub-second query latency on aggregates, exactly-once semantics, and fraud-resistant click attribution.

## Patterns used

- **[Kafka](../technologies/kafka.md)/Kinesis → Flink** for tumbling 1-minute windows in **event time** (with watermarks for late events). Idempotent SUM upserts into an OLAP store.
- **Lambda architecture for reconciliation:** the Flink path is the speed layer; a daily Spark job over raw S3 events is the source of truth and corrects drift.
- **Signed impression IDs.** The Ad Placement Service hands out a signed ID per impression; the click endpoint verifies the signature (anti-fraud) and dedups via [Redis](../technologies/redis.md) (~16 B/key × 100M/day ≈ **1.6 GB** cache).
- **Write order matters:** stream first, then mark the cache. Reversing the order loses clicks if the cache write fails.
- **Salted partition keys** (`adId:0..N`) for hot ads (Super Bowl Nike spot). Flink strips the suffix before the OLAP upsert; SUM upserts merge concurrent partition outputs safely. See [scaling-writes](../patterns/scaling-writes.md#hot-key-mitigation).

## Key decisions

- **Event time, not processing time.** Out-of-order events still land in the correct minute bucket; watermarks decide when a window can close.
- **Don't store-and-query** in a single OLTP DB at 10k/sec — `GROUP BY` over click history won't meet sub-second latency.
- Per-shard limits (~1 MB/s or 1k records/s for Kinesis) force you to think about partition key cardinality up front.
- Kafka's 7-day retention is the replay safety net — Flink can recover state from a known offset.

## Wrong turns to avoid

- One DB for both ingest and dashboard queries.
- Partitioning by `adId` without salting (one viral ad melts a single shard).
- Trusting "exactly once" without idempotent sinks — exactly-once *processing* still meets at-least-once *delivery* at the boundary; idempotent upserts close the gap.
- Skipping reconciliation. Streaming results drift; the batch layer is what makes them auditable.

## Transferable lesson

For real-time aggregation, the durable pattern is **stream + windowed processor + idempotent OLAP sink + batch reconciliation**. Hot keys are inevitable — design partitioning so a single key can be split with a salt, and the sink can re-merge via SUM-style associative ops.

## See also

- [scaling-writes](../patterns/scaling-writes.md) · [long-running-tasks](../patterns/long-running-tasks.md) · [04-data-flow](../framework/04-data-flow.md)
- [kafka](../technologies/kafka.md) · [time-series-databases](../technologies/time-series-databases.md)
- [cross-cutting-lessons](../cross-cutting-lessons.md)
