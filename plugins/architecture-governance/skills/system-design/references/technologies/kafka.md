---
title: Kafka
parent: "[Technologies](README.md)"
---

# Kafka

## What it is

A **distributed commit log**. A **topic** is a logical stream split into **partitions**; each partition is an append-only sequence with monotonically increasing offsets, replicated across **brokers**. Producers push, consumers pull. Same partition key → same partition, so ordering is per-partition. **Consumer groups** divide partitions among members — each partition is read by exactly one consumer in a group.

## Use it for

- **Async work decoupling** — accept fast, process later (e.g., upload-then-transcode).
- **Stream processing pipelines** — multiple consumer groups read the same log independently.
- **Event sourcing and replay** — rewind to any offset to rebuild state or backfill a new consumer.
- **High-throughput fan-out** — producers easily outpace consumers.

## Don't use it for

- **Storing large blobs.** Keep payloads <1 MB; put videos/files in S3 with pointers in Kafka. See [large-blobs](../patterns/large-blobs.md).
- **Drop-in queue with built-in retries and DLQ.** SQS is friendlier when you want managed retry semantics.
- **Exactly-once "for free."** True end-to-end exactly-once requires idempotent producers, transactional APIs, and idempotent consumers.

## Operational gotchas

- **Delivery semantics** — default is at-least-once; consumers must be idempotent or use Kafka transactions for effective exactly-once.
- **Retention** — `retention.ms` / `retention.bytes` (default ~7 days) governs storage cost and replay window.
- **Partition count** is a scaling ceiling. Too few → can't use more brokers; too many → metadata costs balloon.
- **Hot partitions** — skewed keys overload one broker. Fix with salting, compound keys, or keyless writes when ordering doesn't matter. See [scaling-writes](../patterns/scaling-writes.md#hot-key-mitigation).
- **Replication and `acks`** — replication factor 3 is typical; `acks=all` waits for all in-sync replicas.

## CAP position

CP-leaning when configured with `acks=all` and `min.insync.replicas`.

## Alternatives

- **AWS SQS** — managed queue with retries and DLQ; no replay or fan-out.
- **RabbitMQ** — richer routing (exchanges, topic/headers), per-message acks; smaller-scale work queues.
- **Apache Pulsar** — segmented storage, geo-replication, multi-tenancy at scale.
- **Redis Streams** — lightweight, when you already run Redis.

## See also

- [long-running-tasks](../patterns/long-running-tasks.md) · [scaling-writes](../patterns/scaling-writes.md) · [realtime-updates](../patterns/realtime-updates.md)
- [Uber](../examples/ride-matching-uber.md) (ride requests) · [Ad Click Aggregator](../examples/ad-click-aggregator.md) (event stream)
