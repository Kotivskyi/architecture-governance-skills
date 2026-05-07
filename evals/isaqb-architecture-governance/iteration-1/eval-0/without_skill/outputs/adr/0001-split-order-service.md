# ADR-0001 — Split Order Service into Orders and Fulfillment

- **Status:** Accepted
- **Date:** 2026-05-06
- **Deciders:** Orders team, with input from Platform and Product

## Context

The current monolithic Order Service handles both order intake (latency-sensitive,
customer-facing) and warehouse integration (high-latency, partner-dependent,
flaky). Two concrete pain points:

1. Warehouse outages cause checkout to fail. Customer-visible incidents have
   been traced to warehouse maintenance windows.
2. Two teams want to evolve the two halves independently and the shared codebase
   is now the bottleneck.

## Decision

Split the Order Service into two services along the **intake vs. fulfillment**
seam:

- **Orders** owns order acceptance and is the source of truth for the order
  itself.
- **Fulfillment** owns inventory reservation, warehouse integration, and the
  shipment lifecycle.

The boundary is chosen because it aligns with (a) different operational profiles,
(b) different change rates, and (c) team structure. The two halves already have
limited semantic overlap — most of the shared code is plumbing, not domain.

## Alternatives considered

1. **Keep the monolith, fix the warehouse coupling with circuit breakers.**
   Treats the symptom. Doesn't address team scaling. Rejected.
2. **Three-way split (Orders / Inventory / Shipping).** Premature. We have one
   warehouse partner and one shipment lifecycle. We'd be inventing seams that
   don't exist in the domain yet. Rejected for now; revisit if Fulfillment grows.
3. **Modular monolith with stricter internal boundaries.** Cheaper, but doesn't
   give us deploy independence or fault isolation against the warehouse. The
   primary driver here is fault isolation, which a modular monolith doesn't
   solve. Rejected.

## Consequences

**Positive**

- Order intake stays available during warehouse outages.
- Two teams can ship independently (subject to event-contract rules).
- The fulfillment side can evolve toward more workflow-heavy logic without
  polluting order intake.

**Negative**

- We give up strict consistency between order placement and reservation. See
  ADR-0003.
- Two services to operate, deploy, monitor.
- A new cross-service contract (the Kafka topic) becomes a thing we must govern.

**Neutral**

- Database stays put for now. We are not splitting data in this ADR.
