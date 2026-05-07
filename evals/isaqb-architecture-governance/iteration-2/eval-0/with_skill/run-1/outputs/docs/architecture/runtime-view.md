# Runtime View

## Diagram

```mermaid
C4Dynamic
  title Runtime Flow — Order placement and inventory reservation (happy path)

  Person(customer, "Customer")
  Container(storefront, "Storefront API")
  Container(orders_api, "Orders API")
  ContainerDb(orders_db, "Orders DB")
  Container(orders_relay, "Outbox Relay")
  ContainerQueue(topic_accepted, "orders.accepted.v1")
  Container(ful_consumer, "Fulfillment Consumer")
  ContainerDb(ful_db, "Fulfillment DB")
  Container(warehouse, "Warehouse System")
  ContainerQueue(topic_status, "fulfillment.status.v1")
  Container(notifications, "Notification Service")

  Rel(customer, storefront, "1. Submit checkout")
  Rel(storefront, orders_api, "2. POST /orders (idempotency-key)")
  Rel(orders_api, orders_db, "3. Begin tx; insert order + outbox row")
  Rel(orders_api, storefront, "4. 201 Created (order_id, status=ACCEPTED)")
  Rel(orders_relay, orders_db, "5. Poll unpublished outbox rows")
  Rel(orders_relay, topic_accepted, "6. Publish OrderAccepted; mark row published")
  Rel(ful_consumer, topic_accepted, "7. Consume event")
  Rel(ful_consumer, ful_db, "8. Insert dedupe row + saga state (RESERVING)")
  Rel(ful_consumer, warehouse, "9. POST /reservations")
  Rel(ful_consumer, ful_db, "10. Update saga (RESERVED) with warehouse_ref")
  Rel(ful_consumer, topic_status, "11. Publish ReservationConfirmed")
  Rel(notifications, topic_status, "12. Consume; send confirmation to customer")
```

## Runtime Scenario

- Scenario name: Order placement → Kafka publish → Inventory reservation (happy path).
- Trigger: Customer submits checkout via the Storefront, which calls `POST /orders`.
- Primary actors / systems: Customer, Storefront API, Orders Service (API + Outbox Relay), Kafka topic `orders.accepted.v1`, Fulfillment Consumer, Warehouse System, Kafka topic `fulfillment.status.v1`, Notification Service.
- Expected outcome: Order is durably persisted in Orders DB, the customer receives a synchronous "order accepted" response, the event is published to Kafka and consumed by Fulfillment, the warehouse reservation succeeds, and the customer is notified asynchronously. End-to-end inventory reservation completes within QS-002 bounds.

## Interaction Flow

| Step | Actor / component | Action | Data exchanged |
|------|-------------------|--------|----------------|
| 1 | Customer → Storefront | Submits checkout | Cart contents, customer/shipping info |
| 2 | Storefront → Orders API | `POST /orders` with `Idempotency-Key` header | Order payload (items, totals, customer ref, payment auth result) |
| 3 | Orders API → Orders DB | Open tx; insert into `orders`, `order_items`, **and** `outbox` (event payload + `order_id` + dedupe key) in one tx; commit | SQL writes |
| 4 | Orders API → Storefront | Respond `201 Created` with `order_id`, `status=ACCEPTED`, ETA hint | JSON body |
| 5 | Outbox Relay → Orders DB | Poll for unpublished outbox rows (or use logical decoding stream) | SQL read |
| 6 | Outbox Relay → `orders.accepted.v1` | Publish `OrderAccepted` (key = `order_id`); on broker ack, mark row `published_at` | Avro-encoded event |
| 7 | Fulfillment Consumer ← `orders.accepted.v1` | Consume event (at-least-once) | Avro-encoded event |
| 8 | Fulfillment Consumer → Fulfillment DB | Begin tx; insert into `processed_events` (PK = event id) — duplicate insert ⇒ skip; insert/update `fulfillment_saga` to state `RESERVING`; commit | SQL writes |
| 9 | Fulfillment Consumer → Warehouse | `POST /reservations` with `order_id` and items | JSON request; the warehouse has no idempotency key, but step 8's dedupe guarantees we only call once per event id |
| 10 | Fulfillment Consumer → Fulfillment DB | Update saga to `RESERVED` with `warehouse_ref` | SQL write |
| 11 | Fulfillment Consumer → `fulfillment.status.v1` | Publish `ReservationConfirmed` | Avro event |
| 12 | Notification Service ← `fulfillment.status.v1` | Send customer "your order is confirmed" notification | Email/SMS payload |

## Failure and Recovery Paths

| Failure | Detection | Recovery | User-visible impact |
|---------|-----------|----------|---------------------|
| Payment authorise fails (step 2 internal) | Orders API gets non-2xx from payment gateway | Reject with `402 Payment Required`; no DB row, no outbox row, no event | Customer sees payment-failed error in checkout (same as today) |
| Orders DB write fails after payment auth (step 3) | Tx rollback / DB error | Compensating payment void via existing payment-gateway flow; respond `5xx` | Customer sees "please retry"; idempotency key prevents double-charge on retry |
| Outbox Relay cannot reach Kafka (step 6) | Publish error; row stays unpublished | Relay retries with exponential backoff; the order is already accepted, so customer is unaffected; alert if outbox lag > 60 s (QS-003) | None until SLO breached; then status updates lag |
| Outbox Relay crashes mid-publish (between broker ack and mark-published) | On restart, row is still `unpublished` | Re-publish ⇒ duplicate event in topic; consumer dedupes via `processed_events` (step 8) | None |
| Kafka outage | Producer error in Outbox Relay; consumer lag alarm in Fulfillment | Orders keeps accepting and writing outbox rows (degraded but not down); Fulfillment resumes when Kafka returns and drains backlog | No new reservations during outage; QS-002 measure breached but QS-004 (Orders availability) preserved |
| Warehouse reservation returns transient 5xx (step 9) | Non-2xx from warehouse | Retry with bounded exponential backoff; saga stays in `RESERVING`; dedupe row already exists so no double-reserve risk on consumer reprocessing | Reservation delayed; customer notification delayed |
| Warehouse reservation returns business failure: out of stock (step 9) | 4xx with reason code | Saga to `RESERVATION_FAILED`; publish `ReservationFailed` on `fulfillment.status.v1`; Notification Service informs customer; Orders team handles refund flow (out of scope here) | Customer told stock unavailable; refund initiated |
| Warehouse reservation hangs / no response | Consumer-side timeout | Treat as transient; retry up to N attempts; on max retries, send to dead-letter queue and saga = `STUCK`; SRE / on-call alerted | Reservation delayed; manual intervention needed |
| Duplicate event (re-published from outbox or Kafka redelivery) | `processed_events` insert violates PK | Consumer skips; saga unchanged; no warehouse call | None |
| Schema-registry incompatible event after a producer change | Consumer deserialise error | Alert; consumer halts processing of that key; producer rollback or schema fix; reprocess via admin replay endpoint | Reservation delayed for affected orders |

## Quality Attributes Exercised

- Performance: order-placement latency is bounded by steps 2–4 only; warehouse latency is removed from the synchronous path. Validates QS-001.
- Reliability: outbox + dedupe give at-least-once delivery with exactly-once **effect** at the warehouse, validating QS-003 (no order loss) and bounding inconsistency window QS-002.
- Availability: Orders accepts orders even while Fulfillment / Kafka / Warehouse are down, validating QS-004. Degradation is visible only as delayed reservation/notification.
- Maintainability: failure paths are localised (Orders never has to know about warehouse-specific errors); validates QS-006.
- Observability: each step emits a span on a single `order_id` correlation id (QS-005). Outbox lag, consumer lag, saga-state distribution, and dead-letter count are first-class metrics.
- Other: Consistency is **bounded eventual**, not strong (see ADR-0003). The runtime guarantees a window, not transactional atomicity.
