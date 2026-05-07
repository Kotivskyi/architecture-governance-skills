---
title: "Stage 6: Deep Dives"
parent: "[The Delivery Framework](README.md)"
time_budget: ~10 minutes
---

# Deep Dives (~10 min)

## TL;DR

Harden the [HLD](05-high-level-design.md) against the [NFRs](01-requirements.md), edge cases, and the interviewer's probes. Walk each NFR and show how the design satisfies it. Update the diagram as you go.

## What to do

- Walk **each NFR** and show the design satisfies it.
- Handle edge cases (failures, contention, traffic spikes, network partitions).
- Identify and address bottlenecks.
- Update the diagram as you change the design.
- State trade-offs explicitly: [consistency vs availability](../concepts/cap-theorem.md), sync vs async, normalize vs denormalize, speed vs cost.

## Seniority calibration

- **Junior:** it's acceptable for the interviewer to point at the spots that need attention.
- **Senior+:** you are expected to identify those spots yourself and lead the agenda.

## What good output looks like

- Each NFR is now visibly satisfied.
- Trade-offs are named.
- The interviewer is engaged and nodding rather than steering.

## Common deep-dive territory

| Probe | Page to draw from |
|---|---|
| "What if Redis goes down?" | [caching](../concepts/caching.md) · [redis](../technologies/redis.md) |
| "How would you shard this?" | [sharding](../concepts/sharding.md) · [consistent-hashing](../concepts/consistent-hashing.md) |
| "Can this lose data?" | [cap-theorem](../concepts/cap-theorem.md) · [kafka](../technologies/kafka.md) |
| "How does it search?" | [elasticsearch](../technologies/elasticsearch.md) |
| "What if a celebrity user blows it up?" | [scaling-writes](../patterns/scaling-writes.md) · [social-feed](../examples/social-feed.md) |
| "How do retries not double-charge?" | [03-api-design](03-api-design.md) (idempotency) · [multi-step-processes](../patterns/multi-step-processes.md) |

## Pitfalls

- Talking over the interviewer.
- Pushing back defensively on feedback.
- Failing to update the design after discovering a problem.
- Exhausting the deep-dive budget on one NFR while ignoring others.

## See also

- [What interviewers grade on](strong-vs-weak-signals.md)
- [Framework pitfalls](pitfalls.md)
- [Anti-pattern checklist](../reference/anti-pattern-checklist.md)
