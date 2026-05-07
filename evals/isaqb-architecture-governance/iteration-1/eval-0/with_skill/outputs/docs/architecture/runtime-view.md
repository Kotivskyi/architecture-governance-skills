# Runtime View

This view captures the runtime scenarios that exercise the consistency
model. The team's stated concern — consistency between order placement
and inventory reservation — is the reason these flows are documented.

## Runtime Scenario

- Scenario name: **Place an order and reserve inventory** (happy path).
- Trigger: Authenticated API client calls `POST /orders` with a valid order payload.
- Primary actors / systems: API client, Orders service, Orders DB, Kafka (`orders.events.v1`, `fulfillment.events.v1`), Fulfillment service, Fulfillment DB, WMS.
- Expected outcome: Order is accepted synchronously and the client receives `201 Created` with `status=ACCEPTED`. Within QS-001 latency budget, inventory is reserved at the WMS and the order's status transitions to `RESERVED` (or, if WMS rejects for stock, to `REJECTED_OUT_OF_STOCK`).

## Interaction Flow

| Step | Actor / component | Action | Data exchanged |
|------|-------------------|--------|----------------|
| 1 | API client → Orders API | `POST /orders` with idempotency key | Order payload, `Idempotency-Key` header |
| 2 | Orders / Domain layer | Validate; decide accept / reject on intake rules | — |
| 3 | Orders / Outbox writer | In a single DB transaction: insert order row + insert outbox row (`OrderPlaced` event payload) | DB transaction |
| 4 | Orders / API layer | Return `201 Created` to client (`status=ACCEPTED`) | HTTP response |
| 5 | Orders / Outbox publisher (background) | Poll outbox, publish `OrderPlaced` to `orders.events.v1`, mark outbox row published | Kafka produce |
| 6 | Fulfillment / Event consumer | Consume `OrderPlaced`; check idempotency table; if new, insert state row `Pending` | DB write |
| 7 | Fulfillment / Reservation orchestrator | Transition to `Reserving`; call WMS reserve API with idempotency key | Sync REST to WMS |
| 8 | WMS | Reserve inventory; respond `OK` (or `OUT_OF_STOCK`, or transient error) | REST response |
| 9 | Fulfillment / Reservation orchestrator | Transition to `Reserved` (or `Rejected`); write outbox row for `OrderReserved` / `OrderRejected` | DB transaction |
| 10 | Fulfillment / Outcome publisher | Publish outcome to `fulfillment.events.v1`; commit Kafka offset for step-6 message | Kafka produce + commit |
| 11 | Orders / Status read model | Consume outcome event; update materialised order status | DB write |
| 12 | API client (later poll) | `GET /orders/{id}` returns `status=RESERVED` | HTTP response |

Steps 1–4 are synchronous to the client. Steps 5–12 are asynchronous; the client sees the outcome via subsequent reads or via webhooks (existing mechanism, out of scope here).

## Failure and Recovery Paths

| Failure | Detection | Recovery | User-visible impact |
|---------|-----------|----------|---------------------|
| Orders crashes between step 3 and step 5 (after DB commit, before Kafka publish) | Outbox publisher restarts and finds unpublished outbox rows | Outbox publisher publishes the event on recovery; idempotency in Fulfillment handles any duplicate | None — order is accepted; reservation is delayed by the recovery time |
| Orders → Kafka publish fails (broker unavailable, network partition) | Publisher retry / circuit breaker | Outbox row stays unpublished; publisher retries with backoff. Orders intake remains available because the request path does not call Kafka. | None on intake. Reservation latency grows; QS-001 may be breached → AR-001 review trigger |
| Fulfillment crashes after consuming step 6 but before WMS call | Kafka offset not committed | On restart, Fulfillment reconsumes the event; idempotency table prevents duplicate state inserts; WMS call is retried with the same idempotency key | None — reservation delayed by recovery time |
| WMS transient failure (5xx, timeout) | WMS adapter classifies as transient | Fulfillment retries with exponential backoff up to retry budget. State stays `Reserving`. | Reservation delayed |
| WMS hard failure (4xx schema error, retry budget exhausted) | WMS adapter / orchestrator | Event routed to DLQ; on-call alerted; order state set to `RESERVATION_FAILED` (terminal); compensating-action playbook applied (manual reconciliation, customer notification) | Order is visibly stuck in failed state; tracked under QS-003 and AR-001 |
| Duplicate event delivery (Kafka at-least-once) | Fulfillment idempotency table | Duplicate consumption is a no-op; offset committed | None |
| Out-of-order events for the same `orderId` | Should not happen — partitioned by `orderId` | If it does (e.g. partition rebalance bug), state machine rejects illegal transitions and emits a metric | None visible; alert raised |
| `fulfillment.events.v1` consumer (status read model) lags significantly | Lag monitor on Orders consumer group | `GET /orders/{id}` may briefly show `ACCEPTED` after WMS already reserved. Bounded by QS-001. If lag exceeds threshold → AR-001 trigger. | Customer / CS may see stale status during lag window |
| Poison-pill event (deserialisation failure) | Consumer error handler | Routed to DLQ with original payload + stack; alert raised; offset committed to unblock partition | None on new orders; affected order requires manual handling |

## Quality Attributes Exercised

- **Performance:** Steps 1–4 must stay within QS-004 (p99 < 300 ms for order acceptance). Steps 5–11 are governed by QS-001 (p99 < 30 s end-to-end consistency).
- **Reliability:** QS-003 (no order loss). The combination of outbox pattern (steps 3 + 5), Kafka durability, and consumer idempotency (step 6) is what delivers exactly-once *effects* on top of at-least-once delivery.
- **Availability:** QS-002 (Orders intake available when Fulfillment / WMS is down). The fact that step 4 happens before any external call is the design property that makes this true.
- **Operability:** QS-005 (Kafka lag and DLQ observability). Each background component (outbox publisher, consumer, DLQ handler) emits standard metrics; runbooks reference this view.
- **Maintainability:** Failure paths above are the canonical reference for incident response and for any future change to retry / timeout / DLQ thresholds.
