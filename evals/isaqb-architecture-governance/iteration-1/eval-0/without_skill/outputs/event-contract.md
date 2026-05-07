# Event Contract — `orders.events.v1`

This document is the **source of truth** for the cross-service contract between
Orders and Fulfillment. Anything not in here is not part of the contract and may
change without notice.

## 1. Topic

| Property | Value |
|---|---|
| Name | `orders.events.v1` |
| Partitions | 12 (sized for ~10x current peak; revisit at 60% utilization) |
| Replication factor | 3 |
| Retention | 14 days (long enough to replay through a Fulfillment outage) |
| Cleanup policy | `delete` (not compacted; we want the full history of events, not just the latest per key) |
| Partition key | `order_id` (string, UUID) — guarantees per-order ordering |
| Producers | Orders service only |
| Consumer groups | `fulfillment` (others must be approved by Orders team) |

Why a single topic for both `OrderPlaced` and `OrderCancelled`: per-order ordering
matters (a `Cancelled` after a `Placed` for the same `order_id`), and using one
topic with `order_id` as the key gives us that ordering for free. See ADR-0004.

## 2. Envelope

Every event on the topic has the same envelope. Type-specific data goes in `data`.

```json
{
  "event_id":   "uuid-v4",
  "event_type": "OrderPlaced | OrderCancelled",
  "event_version": 1,
  "occurred_at": "2026-05-06T12:34:56.789Z",
  "producer":   "orders",
  "order_id":   "uuid-v4",
  "data":       { ... type-specific ... }
}
```

| Field | Required | Notes |
|---|---|---|
| `event_id` | yes | Unique per event. Used by consumers for dedup. |
| `event_type` | yes | One of the types below. |
| `event_version` | yes | Integer. Bumped on breaking schema changes (rare; see §5). |
| `occurred_at` | yes | ISO-8601, UTC, millisecond precision. |
| `producer` | yes | Logical service name. Future-proofs against more producers. |
| `order_id` | yes | Also used as the Kafka partition key. |
| `data` | yes | Object. Schema depends on `event_type`. |

## 3. Event types (v1)

### 3.1 `OrderPlaced`

```json
{
  "event_type": "OrderPlaced",
  "data": {
    "customer_id": "uuid",
    "placed_at":   "2026-05-06T12:34:56.789Z",
    "currency":    "USD",
    "total_amount_cents": 12999,
    "ship_to": {
      "name":   "string",
      "line1":  "string",
      "line2":  "string|null",
      "city":   "string",
      "region": "string",
      "postal_code": "string",
      "country_code": "ISO-3166-1 alpha-2"
    },
    "lines": [
      {
        "sku": "string",
        "quantity": 1,
        "unit_price_cents": 12999
      }
    ]
  }
}
```

Notes:

- `lines` always non-empty.
- Money is integer cents + currency code. No floats.
- We deliberately include enough data for Fulfillment to do its job without
  ever calling Orders. ("Don't share state, share facts.")

### 3.2 `OrderCancelled`

```json
{
  "event_type": "OrderCancelled",
  "data": {
    "cancelled_at": "2026-05-06T12:35:00.000Z",
    "reason_code":  "CUSTOMER_REQUEST | PAYMENT_FAILED | FRAUD | OTHER",
    "reason_note":  "string|null"
  }
}
```

Cancellation never carries the order body — Fulfillment already has it from the
prior `OrderPlaced` for the same `order_id`.

## 4. Delivery & ordering guarantees

| Guarantee | Provided by |
|---|---|
| **At-least-once delivery to Kafka** | Outbox pattern + idempotent producer (`enable.idempotence=true`). |
| **At-least-once to consumers** | Kafka default. Consumers MUST dedupe by `event_id`. |
| **Per-`order_id` ordering** | Single topic + partition key = `order_id`. |
| **No global ordering** | Not provided. Don't depend on it. |

Consequence: `OrderCancelled` for order X is guaranteed to arrive after
`OrderPlaced` for the same X, in the same partition. Cancellation for order X
is **not** ordered against any event for order Y.

## 5. Schema evolution rules

We use a schema registry (JSON Schema, format TBD by Platform). The contract is
governed by these rules — any change that breaks them must go through an ADR.

**Backward-compatible (allowed without an ADR, just a PR + review):**

- Add an optional field to `data`.
- Add a new `event_type` (consumers ignore unknown types).
- Loosen a constraint (e.g. expand an enum, raise a max length).

**Breaking (requires a new `event_version` and a migration plan):**

- Remove or rename a field.
- Change a field's type.
- Tighten a constraint (shrink an enum, lower a max).
- Change semantics of an existing field.

For breaking changes we run **dual-publish** (`v1` and `v2` side by side) until
all consumers have cut over, then deprecate `v1`. We do not edit history.

## 6. Consumer expectations

A consumer of `orders.events.v1` MUST:

1. Persist the last-seen `event_id` set (or use a transactional inbox) and skip
   duplicates.
2. Handle out-of-order events across different `order_id`s.
3. Tolerate unknown `event_type` values (log + skip, don't crash).
4. Tolerate unknown extra fields in `data` (forward-compat).
5. Surface processing failures to a dead-letter topic
   (`orders.events.v1.fulfillment.dlq`) after N retries; do not block the
   partition forever.
