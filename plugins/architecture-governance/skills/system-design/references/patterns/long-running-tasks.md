---
title: Long-running Tasks
parent: "[Patterns](README.md)"
status: preview-summary
---

# Long-running Tasks

## TL;DR

Operations exceeding typical HTTP timeouts (30–60 s) — video encoding, PDF generation, bulk imports. **"The web server instantly validates the request, pushes a job to a queue, and returns a job ID. Separate worker processes continuously poll the queue."**

## Shape

```
Client
  │  POST /jobs (validation only)
  ▼
Web server ──► Queue (SQS / RabbitMQ / Kafka / Redis Streams)
  │             │
  │  job_id     ▼
  ▼          Worker pool ──► DB / S3 / external service
Status endpoint OR push (SSE / WebSocket)
```

## Components

- Queue
- Worker pool (autoscaled by queue depth)
- Status store (job state, progress)
- DLQ for failures past N retries
- Optional: workflow engine if dependencies between jobs get complex

## Use when

- Work genuinely exceeds the response window.
- Bursty traffic where smoothing helps.

## Don't use when

- The job is short. **"If you have short-running jobs, returning the status of the job synchronously with the request simplifies your architecture dramatically."**
- Many candidates are "quick to pull the trigger on pushing their processing behind a queue, but this is frequently a bad decision."

Queues bring job tracking, retries, DLQs, backpressure, and duplicate-work prevention — don't pay that cost casually.

## Operational checklist

- **Idempotency keys at the worker** — retried jobs don't double the work.
- **Exponential backoff with jitter** on retries.
- **DLQ after N retries** with alerting.
- **Bounded queues with backpressure** — load shedding upstream.
- **Visibility timeout** (or equivalent) sized for the longest legitimate job.
- **Job dependency orchestration** — once dependencies grow, hand off to a [workflow engine](multi-step-processes.md).

## Anti-patterns

- Using a queue to *hide* a permanent capacity shortfall.
- Storing huge payloads in queue messages — keep them in S3, put pointers in the queue. See [large-blobs](large-blobs.md).
- Holding retry timers in process memory — restarts erase them.
- "Hand-rolled Kafka retry" when SQS gives you visibility-timeout primitives free.

## See also

- [scaling-writes](scaling-writes.md) — queue-based buffering as one of four strategies
- [multi-step-processes](multi-step-processes.md) — escalation when DAGs grow
- [kafka](../technologies/kafka.md) · [redis](../technologies/redis.md) (Streams)
- [web-crawler](../examples/web-crawler.md) · [News Feed](../examples/social-feed.md) (fan-out workers)
