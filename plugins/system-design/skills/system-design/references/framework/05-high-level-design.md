---
title: "Stage 5: High-Level Design"
parent: "[The Delivery Framework](README.md)"
time_budget: ~10–15 minutes
---

# High-Level Design (~10–15 min)

## TL;DR

Build the simplest architecture that satisfies the [API](03-api-design.md), and therefore the [requirements](01-requirements.md). Walk it endpoint by endpoint. Verbally flag weak spots; don't solve them yet — that's [deep dives](06-deep-dives.md).

## What to do

- Boxes-and-arrows on Excalidraw or equivalent.
- For **each endpoint**, trace the request from client through services, datastores, and back.
- Annotate the schema fields that actually matter at each datastore. Skip obvious ones (`name`, `email`).
- Verbally flag spots you'll harden later (cache, queue, replica, shard) without diving in.

## What good output looks like

- A complete, relatively simple diagram.
- Every API endpoint has an obvious path.
- State changes are explained out loud.
- Known weak spots are *named* but not yet *solved*.

## Pitfalls

- "Layering on complexity too early, resulting in them never arriving at a complete solution."
- Adding caches/queues/shards because they look good. Justify each from a [quantified NFR](01-requirements.md).
- Drawing a load balancer in front of every internal service — redundant. One at the edge plus a note "internal services are horizontally scaled" is enough.
- Talking over the interviewer. Leave room for probes.

## What you'll likely add later (and where)

| Concern | Page |
|---|---|
| Read traffic dominates | [scaling-reads](../patterns/scaling-reads.md) |
| Write throughput | [scaling-writes](../patterns/scaling-writes.md) |
| Real-time updates | [realtime-updates](../patterns/realtime-updates.md) |
| Contended resources | [dealing-with-contention](../patterns/dealing-with-contention.md) |
| Multi-step / cross-service | [multi-step-processes](../patterns/multi-step-processes.md) |
| Long-running jobs | [long-running-tasks](../patterns/long-running-tasks.md) |
| Large files | [large-blobs](../patterns/large-blobs.md) |

## See also

- [Next: Deep Dives](06-deep-dives.md)
- [Data modeling](../concepts/data-modeling.md)
- [Picking technologies](../technologies/README.md)
