# ADR-0002 — Async communication via Kafka, not synchronous HTTP

- **Status:** Accepted
- **Date:** 2026-05-06

## Context

Once Orders and Fulfillment are separate services (ADR-0001), they must
communicate. Three realistic options:

1. Synchronous HTTP from Orders to Fulfillment during order placement.
2. Async events on Kafka, fire-and-forget from Orders.
3. An orchestrator (workflow engine) coordinating the two sides.

The primary quality goal is **availability of order placement**. The secondary
goal is **no lost orders**.

## Decision

Use **option 2: async events on Kafka**, with a single topic `orders.events.v1`,
partitioned by `order_id`.

## Reasoning

- **Availability.** Orders can accept orders even when Fulfillment or Kafka
  consumers are down. With sync HTTP, a Fulfillment outage would propagate.
  With an orchestrator, the orchestrator becomes a critical path component for
  order placement.
- **Operational fit.** Kafka is already in production for other workloads. No
  new infra category. An orchestrator (Temporal, Camunda, etc.) would be new.
- **Workflow simplicity.** The current state machine is small (`placed`,
  `cancelled`). A workflow engine is overkill. We can revisit if returns,
  partial shipments, or split orders make the flow genuinely workflow-shaped.
- **Per-order ordering.** Kafka with `order_id` as the partition key gives us
  the ordering guarantee we actually need (events for the same order in order)
  without paying for global ordering we don't need.

## Alternatives considered

### Synchronous HTTP

- **Pro:** simpler mental model; immediate feedback if reservation fails.
- **Con:** couples availability of the two services. The whole point of the
  split is to break this coupling. **Rejected.**

### Workflow orchestrator (Temporal/Camunda)

- **Pro:** explicit state, retries, visibility into long-running flows.
- **Con:** adds a new piece of infra and a new failure mode (orchestrator
  outage). The current flow is too small to justify it. **Deferred** —
  revisit if Fulfillment's workflow grows past what choreography handles
  cleanly.

### Direct DB sharing / outbox-as-API

- **Pro:** lowest latency.
- **Con:** turns the DB schema into the contract; couples deploys; defeats the
  split. **Rejected.**

## Consequences

- We accept eventual consistency. ADR-0003 details how we make it safe.
- We accept at-least-once delivery and require consumer-side idempotency.
- We need a schema-governance process for the topic. ADR-0004.
- We need outbox tooling on the producer. ADR-0003.
- Future synchronous read needs (e.g. "show me reservation status") are served
  by Fulfillment's own API, not by callbacks to Orders.
