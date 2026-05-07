---
title: Time Series Databases
parent: "[Technologies](README.md)"
---

# Time Series Databases

## What it is

Purpose-built for **append-mostly streams of (timestamp, tags, fields)** tuples. **Tags** are indexed metadata you filter by (`host`, `region`, `service`); **fields** are the measured values. Storage is LSM-style: a memtable, immutable on-disk files (SSTables / chunks), background compaction.

Compression is the magic:

- **Delta-of-delta** for timestamps — ~1 bit per value.
- **XOR encoding** for floats — ~1.37 bytes per value on average.

This is what makes "100,000 servers × 5 metrics every 10 seconds" tractable.

## Use it for

- **Metrics and observability** at scale.
- **IoT and sensor telemetry** — high frequency, regular intervals.
- **Financial ticks** — prices, volumes, trades over time windows.
- **Anything time-windowed** with downsampling and retention requirements.

## Don't use it for

- **High-cardinality tag dimensions.** User IDs, session IDs, or request IDs as tags blow up the in-memory index. Demote them to fields and accept slower filtering.
- **Complex cross-series aggregations** (true Top-K across millions of series) — push that to a warehouse.
- **General-purpose data** that just happens to have a timestamp. Postgres or DynamoDB is often fine.

## Operational gotchas

- **Cardinality is the cliff.** Watch tag combinations and enforce naming hygiene.
- **Downsampling tiers** are mandatory at scale. Typical pattern: raw 10s for a day, 1m for a week, 5m for a month, 1h for a year.
- **Retention** is dirt-cheap because storage is time-partitioned: drop the partition, no `DELETE` scan.
- **Compression vs CPU.** Aggressive encoding pays off in storage but costs CPU during compaction.

## Tools

| Tool | Strengths | When to pick |
|---|---|---|
| **Prometheus** | Pull-based, observability-first, single-node by default | In-cluster metrics; pair with Thanos/Cortex/Mimir for long-term |
| **InfluxDB** | Push-based, general-purpose TSDB, LSM under the hood | Want a TSDB product, not just metrics |
| **TimescaleDB** | PostgreSQL extension; hyper-partitioned chunks | Want SQL, joins to relational data, TSDB performance in one engine |
| **Cassandra** | LSM model handles time-series well | Already running Cassandra; have known query patterns |

## See also

- [data-modeling](../concepts/data-modeling.md) · [db-indexing](../concepts/db-indexing.md)
- [scaling-writes](../patterns/scaling-writes.md) (hierarchical aggregation)
- [ad-click-aggregator](../examples/ad-click-aggregator.md)
