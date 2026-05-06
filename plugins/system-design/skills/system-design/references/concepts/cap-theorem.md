---
title: CAP Theorem
parent: "[Core Concepts](README.md)"
---

# CAP Theorem

## TL;DR

During a network partition, a distributed system must choose between **Consistency** (every read sees the latest write) and **Availability** (every non-failing node still responds). "In any distributed system, partition tolerance is a must," so in practice CAP is a binary choice between **CP** and **AP** — *for the moments when the network breaks*. The rest of the time you can have both.

## When you need CP

Anything where wrong data is worse than no data.

- Examples: ticket booking ([ticket-booking](../examples/ticket-booking.md)), financial systems, e-commerce inventory.
- Typical CP systems: [PostgreSQL](../technologies/postgresql.md), MySQL, Google Spanner, [DynamoDB](../technologies/dynamodb.md) in strong-consistency mode, ZooKeeper, etcd.

## When you need AP

Anything where being up matters more than being perfectly fresh.

- Examples: social feeds ([social-feed](../examples/social-feed.md)), content platforms, review sites.
- Typical AP systems: [Cassandra](../technologies/cassandra.md), DynamoDB in default multi-AZ mode, [Redis clusters](../technologies/redis.md).

## Common misunderstandings

- **"We chose AP so we don't have consistency"** — wrong. AP systems are usually consistent in normal conditions; the trade-off only bites during a partition.
- **CAP-Consistency vs ACID-Consistency.** Different things with the same name. CAP-C: replicas agree. ACID-C: transactions preserve invariants.
- **Treating CAP as a three-way slider.** It's not — partition tolerance is non-negotiable; you choose between C and A under partition.
- **Picking one mode for the whole system.** Real products mix:
  - [Ticketmaster](../examples/ticket-booking.md): CP for seat booking, AP for event browsing.
  - Tinder: CP for matching, AP for profile viewing.

## Consistency spectrum

When "strong vs eventual" is too coarse:

- **Strong** — every read sees the latest committed write.
- **Causal** — operations causally related are seen in order; concurrent ones can vary.
- **Read-your-own-writes** — a client always sees its own writes immediately.
- **Eventual** — replicas converge; readers may briefly see stale data.

## Interview heuristic

> *"Would it be catastrophic if users briefly saw inconsistent data?"*
> Yes ⇒ CP. No ⇒ AP. Then say which subsystem you're answering for, because the answer can differ across features in the same product.

## Trade-offs / pitfalls

- Using CAP to justify a database choice without saying *which feature* and *under what failure*.
- Claiming Spanner "beats CAP." It doesn't — under a true partition, Spanner stops accepting writes (CP); it just makes partitions extremely rare.
- Forgetting AP systems still need conflict resolution (last-write-wins, CRDTs, vector clocks) when partitions heal.

## See also

- [data-modeling](data-modeling.md) — picking a store implies a CAP position
- [dealing-with-contention](../patterns/dealing-with-contention.md) — locks vs OCC vs sagas
- [Technologies](../technologies/README.md) — each tech's CAP position is annotated
