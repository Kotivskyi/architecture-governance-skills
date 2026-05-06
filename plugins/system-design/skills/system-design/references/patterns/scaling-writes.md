---
title: Scaling Writes
parent: "[Patterns](README.md)"
status: preview-summary
---

# Scaling Writes

## TL;DR

"Write scaling isn't (only) about throwing more hardware at the problem" — architectural choices dominate. Apply the four strategies in order; each step becomes more disruptive than the last.

## Four primary strategies

### 1. Vertical scaling and DB choice

- Bigger instance, the right engine for the workload.
- Modern databases handle "tens of thousands of writes per second" — consider this the floor before sharding.

### 2. Sharding and partitioning

- **Horizontal sharding** by key for OLTP. See [sharding](../concepts/sharding.md).
- **Vertical partitioning** — split entity types across stores (e.g. metadata in Postgres, blobs in S3, search in Elasticsearch).

### 3. Queue + load shedding for bursts

- Write-buffering smooths spikes. See [long-running-tasks](long-running-tasks.md) and [kafka](../technologies/kafka.md).
- Explicit load shedding prevents overload during extreme demand.
- **Anti-pattern:** using a queue to *hide* a permanent capacity shortfall.

### 4. Batching and hierarchical aggregation

- Group writes for I/O efficiency.
- Multi-level aggregation (local → regional → global) for metrics and aggregates. See [ad-click-aggregator](../examples/ad-click-aggregator.md).

## When to apply

- Sustained write rates that capacity math shows exceed a single DB.
- Hard limits hit on disk I/O, CPU, or network bandwidth.

## When NOT to apply

- A single replica set with batching/async still has headroom.
- Sharding at 500 GB or because "I need scale" is premature.
- Choosing NoSQL "for scale" without analyzing the access pattern is a yellow flag.

## Hot-key mitigation

The "celebrity problem" — one key with 1000x normal traffic.

- **Salting** — `hot_key:0..N`; merge at read time. Key technique used by [Ad Click Aggregator](../examples/ad-click-aggregator.md) for hot ads.
- **Compound shard keys** — `hash(user_id + date)` to spread one user's writes.
- **Pinning** — celebrity accounts on dedicated shards.
- **Dynamic split/merge** — DynamoDB partition splits, MongoDB balancer, Vitess.

## Resharding

- Naive `% N` is brittle. Use [consistent-hashing](../concepts/consistent-hashing.md) from the start.
- Real systems: Cassandra (vnodes + CH), DynamoDB (auto split), MongoDB (balancer), Vitess/Citus (operator-driven online resharding).

## Numbers worth remembering

- Aurora ~256 TB ceiling.
- ~50K writes/s strains a single instance.
- "Start with 64 shards, which gives us room to grow."

## See also

- [sharding](../concepts/sharding.md) · [consistent-hashing](../concepts/consistent-hashing.md)
- [long-running-tasks](long-running-tasks.md) · [kafka](../technologies/kafka.md)
- [Uber](../examples/ride-matching-uber.md) · [Ad Click Aggregator](../examples/ad-click-aggregator.md)
