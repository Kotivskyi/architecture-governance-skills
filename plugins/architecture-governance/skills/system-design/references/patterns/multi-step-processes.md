---
title: Multi-step Processes
parent: "[Patterns](README.md)"
status: preview-summary
---

# Multi-step Processes (Workflows / Sagas)

## TL;DR

Business flows that span services and must survive crashes, retries, and external-call failures. **"Building reliable multi-step processes in distributed systems is startlingly hard."** Default to a simple orchestrator; escalate to a workflow engine when failures, retries, and compensating actions begin to interweave with business logic.

## Escalation ladder

1. **Single-server orchestration** — one service drives the steps with retries and a state column. Fine for short, in-process flows.
2. **Event sourcing** — state derived by replaying events; great auditability, more complex to evolve.
3. **Workflows / durable execution** — Temporal, AWS Step Functions, Cadence. Declarative workflows survive crashes/deployments and offer effective exactly-once semantics.

## Use when

- Multi-service flows that must be reliable across failures (order fulfillment, onboarding, payments).
- Flows whose duration spans hours/days.
- Logic where retries, compensations, and state transitions are starting to dominate the code.

## Don't use when

- A single service can complete the work synchronously without external side effects.
- A simple [job queue](long-running-tasks.md) meets the bar.

## Saga pattern

When you can't have a distributed transaction across services:

- Forward steps that mutate each service.
- Each step has a **compensating action** that undoes its effect.
- On failure, run compensations in reverse order.
- Each step must be **idempotent** so retries are safe.

Prefer a saga to two-phase commit, which is "slow and fragile."

## Pitfalls

- **Workflow versioning during deploys** — long-running workflows running old code see new code paths.
- **State size growth** — accumulating workflow state can bloat unboundedly.
- **External (human) events** — designing for waits that span days.
- **Idempotency every external-call boundary** — without it, retries double-charge, double-send, double-ship.
- Hand-rolling retry/timer state in process memory — a deploy or crash erases it.

## See also

- [dealing-with-contention](dealing-with-contention.md) — sagas vs distributed locks vs OCC
- [long-running-tasks](long-running-tasks.md) — when a queue is enough vs when you need a workflow engine
- [api-design](../concepts/api-design.md) — idempotency at every external API
- [Worked example: Ticketmaster](../examples/ticket-booking.md) (idempotent Stripe webhooks)
