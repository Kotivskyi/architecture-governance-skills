# ADR-0004 — Event schema, topic layout, and versioning

- **Status:** Accepted
- **Date:** 2026-05-06

## Context

Once we commit to event-driven communication (ADR-0002, ADR-0003), the topic
layout and the schema-evolution rules are the **most expensive thing to change
later**. They are the inter-team contract.

The team has not used Kafka for cross-service contracts before, so we want to
make the choices explicit instead of relying on tribal knowledge.

## Decision

### Topic layout

- **One topic** for both `OrderPlaced` and `OrderCancelled`:
  `orders.events.v1`.
- Partition key: `order_id`.
- 12 partitions, replication factor 3, 14-day retention, `delete` cleanup
  policy.
- Single producer (Orders). Other producers are not allowed without an ADR.

### Envelope

A common envelope for all events on the topic, with a polymorphic `data` field.
See [`event-contract.md`](../event-contract.md) for the full schema.

### Versioning

- The major version is in the topic name (`...v1`). Breaking changes ship a
  new topic (`...v2`) and producers dual-publish during the migration window.
- Within a major version, `event_version` in the envelope tracks
  backward-compatible evolution. Consumers must tolerate higher versions and
  unknown fields.
- Schemas live in a shared `event-schemas` repo, validated in CI on both
  producer and consumer sides.

### Naming

- `domain.events.vN` for event topics (e.g. `orders.events.v1`).
- `<topic>.<consumer-group>.dlq` for dead-letter topics
  (e.g. `orders.events.v1.fulfillment.dlq`).

## Reasoning

### Why one topic, not one per event type

- Per-`order_id` ordering is required: a `Cancelled` after a `Placed` for the
  same order must be processed in that order.
- With one topic + key-based partitioning, ordering is free.
- With one topic per event type, we'd need cross-topic ordering (hard) or a
  different mechanism (e.g. order-level locks in the consumer). Not worth it.

### Why version in the topic name *and* the envelope

- Topic-name version is for breaking changes. Cheap to have, expensive to need.
- Envelope version is for the common "we added a field" case. Lets consumers
  branch on minor versions without needing a new topic.

### Why `delete` cleanup, not `compact`

- We want the **history** of events (placed, then cancelled) so consumers and
  reconciliation can reason about it. Compaction would erase that history.

### Why 12 partitions

- Chosen by current peak ÷ target per-partition throughput, with 10x headroom.
- Re-partitioning a key-ordered topic later is painful, so we err on the
  generous side.

## Alternatives considered

- **Topic per event type** — rejected for ordering reasons (above).
- **Topic per tenant / region** — premature. Revisit if multi-region becomes a
  hard requirement.
- **Avro / Protobuf instead of JSON Schema** — open. Defaulting to JSON Schema
  for tooling simplicity and human readability. If payload size becomes a real
  cost driver, switching the wire format is a non-breaking change provided the
  schema registry abstracts it.
- **No envelope, raw event-typed payloads** — rejected. The envelope gives us
  routing, dedup, and observability fields without coupling them to event type.

## Consequences

- The `event-schemas` repo and its CI become a shared dependency for both
  teams. Owned jointly; PRs require review from both sides for any change to
  shared schemas.
- The naming convention is now load-bearing. New topics should follow it.
- Breaking the envelope is an ADR-level event, not a regular PR.
