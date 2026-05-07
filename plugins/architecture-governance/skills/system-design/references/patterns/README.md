---
title: Patterns
parent: "[System Design Wiki](../README.md)"
---

# 🧩 Patterns

Reusable design shapes you'll deploy in the [HLD](../framework/05-high-level-design.md) and [Deep Dives](../framework/06-deep-dives.md) stages. Stance: **start simple, escalate only when a specific [requirement](../framework/01-requirements.md) demands it.**

## Pages

- [Real-time updates](realtime-updates.md) — polling → SSE → WebSockets → WebRTC ladder
- [Dealing with contention](dealing-with-contention.md) — DB locks, OCC, distributed locks, sagas, reservation-with-TTL
- [Multi-step processes](multi-step-processes.md) — orchestrator → event sourcing → durable execution
- [Scaling reads](scaling-reads.md) — DB optimization → replicas → cache → CDN
- [Scaling writes](scaling-writes.md) — vertical → shard → queue + load shed → batch / hierarchical aggregation
- [Handling large blobs](large-blobs.md) — presigned URLs, CDN, multipart, lifecycle
- [Long-running tasks](long-running-tasks.md) — job queue, worker pool, status, DLQ

> **Note:** All seven pattern pages on HelloInterview are paywalled; this wiki distills publicly accessible preview material plus the framework's free overview.

## See also

- [HLD](../framework/05-high-level-design.md) · [Deep Dives](../framework/06-deep-dives.md)
- [Technologies](../technologies/README.md) — what implements each pattern
- [Worked examples](../examples/README.md) — patterns combined in practice
