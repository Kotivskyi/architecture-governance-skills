---
name: system-design
description: Apply the HelloInterview "System Design in a Hurry" framework to system design discussions, design-doc reviews, and interview prep. Use when the user is designing a distributed system, drafting a design doc, reviewing one, picking infrastructure (Redis, Kafka, Cassandra, DynamoDB, etc.), or practicing for a system design interview. Triggers on phrases like "design a system for X", "system design interview", "review this design", "should we use Redis/Kafka/Cassandra", "how would you scale X", "what's the right shard key", "design doc", "high-level design", "what's the CAP position", "how should I shard".
version: 0.3.0
---

# Skill: system-design

A condensed reference and process guide for designing distributed systems. Distilled from HelloInterview's "System Design in a Hurry" curriculum (https://www.hellointerview.com/learn/system-design/).

## Knowledge base location

The full reference corpus is bundled with the skill under `references/` (relative to this `SKILL.md`). When the skill is installed at `.agents/skills/system-design/`, that resolves to `.agents/skills/system-design/references/`.

**For any non-trivial design question, READ the relevant reference page** before answering — the bundled references have the full context, source quotes, numbers, and cross-references. Use the index below to pick the right page.

## Article Index (49 pages)

### 🧭 Framework (`references/framework/`)

The 4-stage process for any system design discussion.

| File | Topic |
|---|---|
| `framework/README.md` | Hub + stage table |
| `framework/01-requirements.md` | Functional + quantified non-functional reqs |
| `framework/02-core-entities.md` | 2–5 well-named nouns |
| `framework/03-api-design.md` | REST/RPC/GraphQL, idempotency, auth |
| `framework/04-data-flow.md` | Optional: pipeline-shaped systems |
| `framework/05-high-level-design.md` | Boxes-and-arrows, endpoint by endpoint |
| `framework/06-deep-dives.md` | Hardening against NFRs |
| `framework/how-to-prepare.md` | Phased prep plan |
| `framework/strong-vs-weak-signals.md` | What interviewers grade |
| `framework/pitfalls.md` | Anti-patterns when applying the framework |

### 🧠 Core Concepts (`references/concepts/`)

| File | Topic |
|---|---|
| `concepts/README.md` | Hub |
| `concepts/networking.md` | TCP/UDP, HTTP, gRPC, WebSockets, SSE, L4/L7 LB |
| `concepts/api-design.md` | REST vs RPC vs GraphQL, idempotency, pagination, versioning |
| `concepts/data-modeling.md` | DB picker, normalize-vs-denormalize, schema for read/write |
| `concepts/caching.md` | Cache-aside, write-through, eviction, stampede |
| `concepts/sharding.md` | When, choosing a key, hot keys, rebalancing |
| `concepts/consistent-hashing.md` | Hash ring, virtual nodes, failure modes |
| `concepts/cap-theorem.md` | CP vs AP, common misunderstandings, consistency spectrum |
| `concepts/db-indexing.md` | B-tree, LSM, hash, inverted; when to index |

### 🧩 Patterns (`references/patterns/`)

| File | Topic |
|---|---|
| `patterns/README.md` | Hub |
| `patterns/realtime-updates.md` | Polling → SSE → WebSockets → WebRTC ladder |
| `patterns/dealing-with-contention.md` | DB locks, OCC, distributed locks, sagas, reservation+TTL |
| `patterns/multi-step-processes.md` | Orchestrator → event sourcing → durable execution (Temporal) |
| `patterns/scaling-reads.md` | Index → replicas → cache → CDN |
| `patterns/scaling-writes.md` | Vertical → shard → queue + load shed → batch / hierarchical |
| `patterns/large-blobs.md` | Presigned URLs, CDN, multipart, lifecycle |
| `patterns/long-running-tasks.md` | Job queue, worker pool, status, DLQ |

### 🛠️ Technologies (`references/technologies/`)

| File | Topic |
|---|---|
| `technologies/README.md` | Decision cheatsheet + picking flow |
| `technologies/redis.md` | In-memory KV, structures, locks, pub/sub, geo |
| `technologies/elasticsearch.md` | Inverted index, search, log analytics |
| `technologies/kafka.md` | Distributed commit log, partitions, consumer groups |
| `technologies/api-gateway.md` | Single ingress; auth, rate limiting, TLS |
| `technologies/cassandra.md` | Wide-column LSM, AP, query-first modeling |
| `technologies/dynamodb.md` | Managed serverless KV; GSI/LSI, single-table |
| `technologies/time-series-databases.md` | Prometheus, InfluxDB, TimescaleDB |
| `technologies/postgresql.md` | Default OLTP — ACID, joins, MVCC |

### 📐 Worked Examples (`references/examples/`)

| File | Topic |
|---|---|
| `examples/README.md` | Hub |
| `examples/url-shortener-bitly.md` | Extreme read:write skew, ID generation |
| `examples/ticket-booking.md` | Strong consistency on contended inventory, reservation TTL |
| `examples/social-feed.md` | Celebrity fan-out, hybrid push/pull, replicated cache |
| `examples/ride-matching-uber.md` | Geohashing, in-memory location, durable matching |
| `examples/web-crawler.md` | Frontier queue, dedup, politeness, pipelined stages |
| `examples/ad-click-aggregator.md` | Streaming + lambda reconciliation, salted partitions |

### 📋 Quick Reference (`references/reference/`)

| File | Topic |
|---|---|
| `reference/README.md` | Hub |
| `reference/numbers-to-know.md` | Latencies, capacities, throughput rules |
| `reference/anti-pattern-checklist.md` | Scan list when reviewing a design |
| `reference/decision-flow.md` | Whole framework as a flowchart |

### 🪡 Cross-cutting

| File | Topic |
|---|---|
| `cross-cutting-lessons.md` | Patterns that recur across all examples |
| `README.md` (root) | Master index of the bundled references |

## How to use this skill

1. **For ad-hoc questions** ("should I use Redis or DynamoDB?"): consult the relevant `technologies/*.md` page directly.
2. **For interview practice / design discussions**: walk the user through the 4-stage framework, anchoring in `framework/*.md`.
3. **For design-doc reviews**: scan against `reference/anti-pattern-checklist.md` and pull citations from concept/pattern pages.
4. **For "design X" prompts**: pick the closest worked example in `examples/` as a precedent, but **reason from requirements**, never recite.

## The framework (4 stages, ~35–45 min)

| Stage | Time | Key output | Wiki page |
|---|---|---|---|
| Requirements | ~5 min | 3 prioritized functional + 3–5 quantified NFRs | `framework/01-requirements.md` |
| Core Entities | ~2 min | 2–5 well-named nouns | `framework/02-core-entities.md` |
| API / System Interface | ~5 min | 3–4 endpoints; auth via token | `framework/03-api-design.md` |
| Data Flow (optional) | ~5 min | Numbered pipeline | `framework/04-data-flow.md` |
| High-Level Design | ~10–15 min | Boxes-and-arrows, walk endpoint by endpoint | `framework/05-high-level-design.md` |
| Deep Dives | ~10 min | Each NFR satisfied; trade-offs named | `framework/06-deep-dives.md` |

**Cardinal sin**: failing to deliver a complete, working design.

## Decision flow (during HLD / Deep Dives)

| Need | Ladder | Detail page |
|---|---|---|
| Read-heavy | indexing → denormalization → replicas → cache (Redis) → CDN | `patterns/scaling-reads.md` |
| Write-heavy | vertical → shard (consistent hashing) → queue+shed → batch/hierarchical | `patterns/scaling-writes.md` |
| Real-time | polling → SSE → WebSockets only as the previous fails | `patterns/realtime-updates.md` |
| Contention | DB atomicity → OCC → Redis NX-EX → saga (never 2PC) | `patterns/dealing-with-contention.md` |
| Long-running | sync if <30 s; otherwise enqueue + job ID + status endpoint | `patterns/long-running-tasks.md` |
| Large blobs (>~10 MB) | S3 + presigned URLs + CDN; metadata in DB | `patterns/large-blobs.md` |
| Multi-step cross-service | workflow engine (Temporal); each step idempotent | `patterns/multi-step-processes.md` |
| Search | CDC → Elasticsearch projection from primary store | `technologies/elasticsearch.md` |
| Geo | Redis GEO / PostGIS / ES geo (skip for tiny datasets) | `technologies/redis.md` |
| Aggregation at scale | stream + windowed processor + idempotent OLAP sink + batch reconciliation | `examples/ad-click-aggregator.md` |

## Picking infrastructure (one-liners)

- **Fast reads in front of a slow store** → Redis. Memcached if pure caching.
- **Search / faceted filtering** → Elasticsearch from a primary store.
- **Durable async with replay** → Kafka. SQS for managed queue + DLQ.
- **Single ingress for many services** → API gateway. Service mesh for east-west.
- **High writes, availability-first, known queries** → Cassandra (self-hosted) or DynamoDB (managed AWS).
- **Metrics / IoT** → TSDB. Prometheus in-cluster, InfluxDB general, TimescaleDB for SQL+joins.
- **Joins / transactions / ad-hoc** → Postgres. Project hot paths into specialty stores.

## Top anti-patterns to flag in reviews

See `reference/anti-pattern-checklist.md` for the full list. Quick scan:

- Functional reqs unprioritized; NFRs without numbers.
- User identity from request body (auth red flag).
- Caches/queues/shards added without a measured bottleneck.
- Cache strategy without key, structure, eviction, invalidation.
- Queue used to hide a permanent capacity shortfall.
- Long-held interactive DB row locks.
- WebSockets without ruling out SSE/polling.
- Sharding on low-cardinality or skewed key.
- Hot-key cache sharded by the hot key (replicate instead).
- Synchronous celebrity fan-out.
- DynamoDB with many GSIs (relational fit).
- Elasticsearch as primary store of record.
- Cassandra for ad-hoc analytics.
- Streaming pipeline without idempotent sinks or batch reconciliation.
- 2PC instead of saga.

## Cross-cutting lessons (from `cross-cutting-lessons.md`)

- **Reservation-with-TTL** (Redis `SET … NX EX`) is the canonical contention primitive.
- **Replicate hot keys, shard cold ones.** Cache topology mirrors access distribution.
- **Eventual consistency for signals; strong consistency for decisions.**
- **Pick the shard key by access pattern, not by entity identity.**
- **Idempotency at the sink** is what makes "exactly once" real.
- **Push work to the client** when durability is cheap to lose.
- **Pin a concrete throughput number first;** the architecture falls out of it.
- **Split read and write paths** when the ratio is asymmetric (≥100:1).

## Useful numbers (full table at `reference/numbers-to-know.md`)

- L1 ~1 ns · RAM ~100 ns · SSD random read ~0.1 ms · Cross-region 50–150 ms
- Redis ~1 ms vs Postgres ~50 ms uncached (50× speedup)
- Aurora storage ceiling ~256 TB
- DynamoDB partition ~3,000 RCU / ~1,000 WCU; item size cap 400 KB
- Kafka payload <1 MB recommended; default retention 7 days
- Modern DB sustains tens of thousands of writes/sec; ~50K writes/s strains a single instance
- Read:write ratios commonly 10:1 → 100:1+
- gRPC + Protobuf ≈ 10× JSON-over-HTTP throughput
- Move payloads >~10 MB to object storage

## Behavioral reminders

- **Anchor in the framework.** Don't dive straight to "use Redis here."
- **Quantify NFRs.** Push for a number on every non-functional requirement.
- **Start simple, escalate from a measured bottleneck.**
- **Name trade-offs out loud.** Especially CAP, sync vs async, normalize vs denormalize, speed vs cost.
- **Refuse to memorize.** Reason from requirements; cite worked examples by analogy, not by recipe.
- Interviewers actively probe to detect memorized answers — they'll doubt your reasoning to see if it survives.

## Composition with other architecture skills

When other architecture skills are loaded in the same session, **this skill's framework outputs are the source for their structured artefacts** — not parallel documents.

- **`isaqb-architecture-governance`** is loaded → the framework's stages map directly into iSAQB artefacts. Don't produce a standalone "design doc"; populate the iSAQB views instead:
  - **Stage 1 Requirements** → `docs/architecture/architecture-vision.md` (Architecture Goals / Constraints / Quality Attribute Priorities) **and** `docs/architecture/quality-scenarios.md` (the quantified non-functional requirements expressed as `QS-NNN` Stimulus / Environment / Response / Measure scenarios).
  - **Stage 2 Core Entities** → enumerated in `docs/architecture/context-view.md` (System Context) and `docs/architecture/building-block-view.md` (Level 1 building blocks).
  - **Stage 3 API / System Interface** → `docs/architecture/context-view.md` (External Interfaces table).
  - **Stage 4 Data Flow** (when applicable) → `docs/architecture/runtime-view.md` (Interaction Flow + Failure and Recovery Paths).
  - **Stage 5 High-Level Design** → `docs/architecture/building-block-view.md` (Level 1 / Level 2 tables) plus any C4 diagrams produced by the `c4-architecture` skill embedded in those views.
  - **Stage 6 Deep Dives** → individual ADRs under `docs/architecture/adr/0001-*.md`. One deep dive = one ADR with at least two alternatives considered.

- **`secure-architecture-governance`** is loaded → security-relevant NFRs from Stage 1 go into `docs/security/security-quality-scenarios.md` (`S-NN` IDs) **not** the general `quality-scenarios.md`. Threat-modeling deep dives go into `docs/security/threat-model.md` (STRIDE × CIA matrix). Security-significant decisions go into `docs/security/adr/S-ADR-NNN-*.md`, not the general `docs/architecture/adr/`.

- **`c4-architecture`** is loaded → the boxes-and-arrows diagrams referenced in Stage 5 (High-Level Design) and Stage 4 (Data Flow) are produced as C4 Mermaid diagrams. They live inside the iSAQB view files when iSAQB is also loaded; otherwise under `docs/architecture/diagrams/`.

If none of those skills are loaded, **don't impose a filing convention**. This framework is a thinking tool, not a filing system — produce the design wherever the conversation lives: a single markdown file, a doc, a notebook entry, an inline reply. The output's value is in the reasoning (Requirements → Core Entities → API → HLD → Deep Dives), not in the path. Resist the urge to invent a folder.

## When the references aren't accessible

If the bundled `references/` directory isn't available (skill copied without its references, etc.), this SKILL.md alone is enough for triage. Fall back to:

1. The framework table above.
2. The decision flow above.
3. The infrastructure picker above.
4. The anti-pattern scan above.

But **prefer reading the bundled reference page directly** when it's available — the source citations and worked examples there matter for credibility.
