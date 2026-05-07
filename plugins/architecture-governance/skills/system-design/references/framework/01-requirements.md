---
title: "Stage 1: Requirements"
parent: "[The Delivery Framework](README.md)"
time_budget: ~5 minutes
---

# Requirements (~5 min)

## TL;DR

Establish what the system must do (functional) and how it must perform (non-functional). Drive to **3 prioritized functional** requirements and **3–5 quantified non-functional** requirements. Skip ritual capacity math unless a number directly drives a design decision.

## What to do

1. Split into **functional** ("Users/Clients should be able to…") and **non-functional** ("The system should be…").
2. Prioritize. Long unprioritized lists hurt more than help.
3. Quantify NFRs. "Low latency" without a number is not a requirement; "p99 < 500 ms for search" is.
4. Reach for the NFR checklist when you stall:
   - [CAP positioning](../concepts/cap-theorem.md) (consistency vs availability under partition)
   - Environment constraints (mobile, bandwidth, offline)
   - Scalability (read/write ratio, bursty traffic)
   - Latency targets (per endpoint)
   - Durability
   - Security
   - Fault tolerance
   - Compliance

## What good output looks like

- Three crisp functional bullets, in priority order
- 3–5 NFRs each with a number
- The interviewer either nods or amends — silence is fine; you're not waiting for permission

## Capacity estimation

Often unnecessary upfront. The HelloInterview position: do the math inline, only when it influences the design (e.g., "do we need to shard?"). Pre-emptive capacity-math theater wastes the budget you need for [deep dives](06-deep-dives.md).

## Pitfalls

- Long unprioritized lists.
- Vague NFRs.
- Estimating throughput, then never using the number.
- Skipping NFRs entirely and going straight to drawing.

## See also

- [Next: Core Entities](02-core-entities.md)
- [Scaling reads pattern](../patterns/scaling-reads.md) (informs read NFR)
- [Scaling writes pattern](../patterns/scaling-writes.md) (informs write NFR)
- [Numbers to know](../reference/numbers-to-know.md)
- [Framework pitfalls](pitfalls.md)
