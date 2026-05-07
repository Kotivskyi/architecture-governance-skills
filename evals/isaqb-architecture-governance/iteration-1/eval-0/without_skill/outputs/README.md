# Order Service Split — Architecture Documentation

This directory contains the architecture documentation for splitting the monolithic
Order Service into two services:

- **Orders** — write side. Owns order placement, validation, persistence of orders.
- **Fulfillment** — read side. Consumes order events, integrates with the warehouse
  system, owns inventory reservation and shipment lifecycle.

The two services communicate **asynchronously** over a Kafka topic (`orders.events.v1`).

This is the first written architecture for this system, so the goal is to capture
*just enough* to (a) align the team, (b) make the consistency story explicit, and
(c) give future readers the reasoning behind the decisions. It is deliberately not
an exhaustive enterprise-style document.

## How to read this

Start here, then in this order:

| # | Document | Why read it |
|---|---|---|
| 1 | [`architecture-overview.md`](./architecture-overview.md) | The big picture: components, boundaries, key flows. |
| 2 | [`event-contract.md`](./event-contract.md) | The Kafka topic, the event schemas, evolution rules. |
| 3 | [`consistency-and-failure-modes.md`](./consistency-and-failure-modes.md) | The team's core concern: how Orders and Fulfillment stay consistent. |
| 4 | [`migration-plan.md`](./migration-plan.md) | How we cut over from the monolith without an outage. |
| 5 | [`adr/`](./adr/) | The decisions, with context and trade-offs. |

## Architecture Decision Records

The ADRs capture the load-bearing choices. If you disagree with the design, this is
where to push back.

- [ADR-0001 — Split Order Service into Orders and Fulfillment](./adr/0001-split-order-service.md)
- [ADR-0002 — Async communication via Kafka, not synchronous HTTP](./adr/0002-async-via-kafka.md)
- [ADR-0003 — Eventual consistency with the outbox pattern on the write side](./adr/0003-outbox-and-eventual-consistency.md)
- [ADR-0004 — Event schema, topic layout, and versioning](./adr/0004-event-schema-and-topic-layout.md)

## Status

- **Stage:** proposed. Not yet implemented.
- **Owner:** Orders team (TBD tech lead).
- **Last updated:** 2026-05-06.

## What is intentionally NOT in this document

- Per-endpoint API specs — those live with the service code (OpenAPI).
- Infra (k8s manifests, Terraform) — owned by Platform; referenced here only where
  it affects the architecture (e.g. Kafka cluster choice).
- Detailed data models — captured at the service level. Only the cross-service
  contract is documented here, because that is the part that is expensive to change.
- Performance tuning, observability dashboards — handled operationally.

If something in this list becomes architecturally relevant later, promote it into
its own document or ADR rather than expanding this one.
