---
title: Numbers to Know
parent: "[Quick Reference](README.md)"
status: partial-preview
---

# Numbers to Know

> ⚠️ HelloInterview's full "Numbers to Know" page is paywalled. This list combines its public preview with widely-cited industry baselines.

## Latency

| Quantity | Value |
|---|---|
| L1 cache | ~1 ns |
| L2 cache | ~5 ns |
| Main memory access | ~100 ns |
| SSD random read | ~0.1 ms (100 μs) |
| HDD seek | ~10 ms |
| Datacenter (within AZ) round-trip | <1 ms |
| Cross-AZ (same region) round-trip | 1–2 ms |
| Cross-region round-trip | 50–150 ms (physics floor ~56 ms NYC↔London) |
| Postgres simple read (uncached) | ~50 ms |
| Redis read | ~1 ms |
| CDN-cached page | ~20–40 ms |
| Uncached cross-region request | ~250–300 ms |

## Single-machine ceilings (AWS reference points)

| Resource | Reference |
|---|---|
| General-purpose memory (M6i.32xlarge) | 512 GiB / 128 vCPU |
| Memory-optimized (X1e.32xlarge) | 4 TB RAM |
| High-memory (U-24tb1.metal) | 24 TB RAM |
| Storage-optimized local SSD (i3en.24xlarge) | 60 TB |
| Data-heavy HDD (D3en.12xlarge) | 336 TB |
| Standard instance network | 25 Gbps |
| High-perf instance network | 50–100+ Gbps |

## Service-specific limits

| Quantity | Value | Page |
|---|---|---|
| Aurora storage ceiling | ~256 TB | [sharding](../concepts/sharding.md) |
| DynamoDB partition limits | ~3,000 RCU / ~1,000 WCU | [dynamodb](../technologies/dynamodb.md) |
| DynamoDB item size cap | 400 KB | [dynamodb](../technologies/dynamodb.md) |
| Kafka recommended max payload | <1 MB | [kafka](../technologies/kafka.md) |
| Kinesis shard | ~1 MB/s or 1k records/s | [ad-click-aggregator](../examples/ad-click-aggregator.md) |
| Single-instance DB write pressure | ~50K writes/sec | [sharding](../concepts/sharding.md) |
| Modern DB sustainable writes | tens of thousands/sec | [scaling-writes](../patterns/scaling-writes.md) |
| Read:write ratio (typical) | 10:1 → 100:1+ | [scaling-reads](../patterns/scaling-reads.md) |
| Recommended starting shard count | 64 | [sharding](../concepts/sharding.md) |
| gRPC vs JSON-over-HTTP throughput | ~10x | [networking](../concepts/networking.md) |
| Blob threshold (move to S3) | >~10 MB | [large-blobs](../patterns/large-blobs.md) |
| Typical HTTP timeout | 30–60 s | [long-running-tasks](../patterns/long-running-tasks.md) |

## Quick wins from caching

| Operation | Without | With |
|---|---|---|
| Postgres user-profile read | ~50 ms | Redis ~1 ms (50x) |
| Cross-region request | 250–300 ms | CDN 20–40 ms (~10x) |

## See also

- [anti-pattern-checklist](anti-pattern-checklist.md)
- [decision-flow](decision-flow.md)
- [networking](../concepts/networking.md)
