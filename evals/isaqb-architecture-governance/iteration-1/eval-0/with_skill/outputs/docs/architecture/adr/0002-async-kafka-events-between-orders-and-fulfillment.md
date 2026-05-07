# Architecture Decision Record

## Status

- Proposed / Accepted / Superseded / Deprecated: **Accepted**
- Date: 2026-05-06
- Decision owner: Order Service team lead

## Context

- Problem: ADR-0001 splits the Order Service into Orders and Fulfillment. We need a communication channel between them. The choice of channel directly determines whether we can deliver QS-002 (order intake stays available when Fulfillment / WMS is degraded) and shapes how QS-001 (bounded eventual consistency) and QS-003 (no order loss) can be implemented.
- Forces and constraints:
  - Orders intake must not block on Fulfillment or WMS (QS-002).
  - We must guarantee delivery of accepted orders to Fulfillment exactly once in effect, even across pod restarts and broker failovers (QS-003).
  - The team's platform offers Kafka as the sanctioned async substrate; introducing a different broker would require platform exception and additional ops capability.
  - Per-order ordering matters within Fulfillment's state machine; cross-order ordering does not.
  - Schema evolution will happen over time and must not require synchronised deploys.
- Quality attributes affected: QS-001, QS-002, QS-003, QS-004 (intake latency), QS-005 (operability).

## Decision

- Chosen option: **Async events on Kafka, with one topic `orders.events.v1` (Orders → Fulfillment) and one outcome topic `fulfillment.events.v1` (Fulfillment → Orders / downstream consumers). Topic key is `orderId` to guarantee per-order ordering within a partition. Producer uses `acks=all`; consumer uses manual offset commit after state transition. Topic name is versioned (`v1`) to force explicit migration on incompatible schema changes.**

## Alternatives Considered

| Alternative | Benefit | Drawback | Reason not chosen |
|-------------|---------|----------|-------------------|
| Synchronous REST: Orders calls Fulfillment in-band on `POST /orders` | Simple programming model; immediate consistency; easy to reason about. | Re-introduces availability coupling — if Fulfillment or WMS is down, Orders fails. Defeats QS-002, the primary motivation for the split. | Fails the primary architecture goal. |
| Synchronous REST with circuit breaker / fallback | Slightly mitigates above. | Fallback path is "queue locally and retry" — which is exactly the outbox/event-bus pattern, but home-grown and less reliable. | Worse-engineered version of what Kafka gives us off the shelf. |
| RabbitMQ / AMQP queue | Mature broker; per-message acknowledgement; good for work queues. | Not the platform standard; no team operational experience; harder replay/retention story than Kafka for this team's tooling; would need platform exception. | Constraint: Kafka is the sanctioned substrate; the cost of introducing a second messaging platform exceeds any benefit here. |
| AWS SNS+SQS / Google Pub/Sub | Managed; low ops overhead. | Not available on the platform; would require leaving the platform's networking/security envelope. | Off-platform. |
| Database-as-a-queue (Fulfillment polls Orders' DB or a shared queue table) | No new infrastructure. | Cross-service DB access is explicitly disallowed by ADR-0001; even with a shared queue table, polling is operationally worse than Kafka for this scale. | Conflicts with ADR-0001. |
| Direct gRPC streaming between Orders and Fulfillment | Low latency; typed schemas. | Still synchronous in the availability sense; no durable buffer if Fulfillment is down. | Does not solve QS-002. |
| Async via Kafka (chosen) | Platform standard; durable buffer decouples availability; per-key ordering; mature replay/retention; team has access to existing tooling. | New operational surface for this team (lag, DLQ, rebalances); per-message overhead; eventual consistency must be designed for explicitly (ADR-0003). | — |

## Consequences

- Positive:
  - QS-002 becomes mechanically true: Orders writes to its DB and outbox; the request path never touches Fulfillment or WMS.
  - Kafka durability + `acks=all` + outbox publishing gives the substrate for QS-003.
  - Per-key partitioning gives ordered, parallelisable processing — matches the Fulfillment state machine's needs.
  - Versioned topic name forces a deliberate decision when an incompatible schema change is needed.
- Negative:
  - At-least-once delivery means Fulfillment must be idempotent (handled in ADR-0003 / building-block-view).
  - Eventual consistency window (QS-001) is now part of the customer-visible behaviour.
  - New operational burden: lag monitoring, DLQ handling, rebalance behaviour, broker outages. Tracked under AR-002.
  - Schema evolution discipline becomes architecturally significant — see TD-001 for schema-registry adoption follow-up.
  - Slight per-request overhead from outbox transaction (small; QS-004 absorbs it).
- Follow-up work:
  - ADR-0003 chooses how Orders and Fulfillment write to Kafka reliably (outbox pattern).
  - Topic config (partitions, retention, replication) defined in IaC and reviewed at cutover.
  - DLQ topics provisioned for both consumer groups.
  - Schema-registry adoption is tracked as TD-001 in `architecture-risks.md`.

## Links

- Related specs: `context-view.md`, `architecture-vision.md`
- Related plans: `runtime-view.md`, `deployment-view.md`
- Related risks: AR-002, AR-003, TD-001; accepted trade-off "eventual consistency window in exchange for availability isolation"
- Related scenarios: QS-001, QS-002, QS-003, QS-004, QS-005
