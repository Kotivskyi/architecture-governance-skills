---
title: Distributed Web Crawler
parent: "[Worked Examples](README.md)"
---

# Distributed Web Crawler

## Core challenge

Crawl **10B pages in <5 days** (~25k pages/sec aggregate; ~3,750 pages/sec per machine at 30% utilization → 8 machines), while being polite (1 req/sec/domain), deduping URLs and content, surviving DNS as "70% of thread time" (Mercator), and resuming cleanly on crash.

## Patterns used

- **SQS as the frontier queue.** Visibility timeout doubles as both retry and politeness backoff: defer a message via `ChangeMessageVisibility` when the per-domain crawl-delay hasn't elapsed.
- **Pipelined stages** (URL fetcher → text/URL extractor) so a failure in extraction doesn't lose the fetched HTML, and so each stage can scale independently. See [long-running-tasks](../patterns/long-running-tasks.md).
- **Two-level dedup:** URL hash check before queueing + content hash check after fetch (different URLs, identical content). Bloom filter for cheap probabilistic URL dedup; DB index for authoritative.
- Per-domain **sliding-window rate limit in [Redis](../technologies/redis.md)** plus jitter to break thundering herds.
- DNS caching in-process + round-robin across multiple DNS providers.
- **HTML in S3, not in queue messages.** See [large-blobs](../patterns/large-blobs.md).
- DLQ after 5 retries via SQS redrive.

## Key decisions

- Pick the queue based on what *primitives* it gives you, not just throughput. SQS doesn't have native exponential backoff but visibility timeout lets you build it.
- Treat robots.txt and crawl-delay as *first-class* — cache the parsed result per domain.
- Don't keep retry timers in process memory — a crash loses them and there's no exponential backoff.

## Wrong turns to avoid

- Monolithic single-stage crawler (no fault isolation).
- Storing fetched HTML in the queue.
- In-process retry/backoff bookkeeping.
- Hand-rolled Kafka retry logic when SQS gives you the primitives free.

## Transferable lesson

For **distributed batch over an external resource**, the crucial primitives are: (a) a queue with visibility timeout you can extend, (b) per-key (here: per-domain) rate limits with jitter, (c) staged pipeline so any stage's crash is recoverable, (d) blob storage out-of-band from the queue. This template generalizes to any scraping, ETL, or fan-out-and-fetch system.

## See also

- [long-running-tasks](../patterns/long-running-tasks.md) · [large-blobs](../patterns/large-blobs.md)
- [04-data-flow](../framework/04-data-flow.md) (this is a pipeline-shaped problem)
