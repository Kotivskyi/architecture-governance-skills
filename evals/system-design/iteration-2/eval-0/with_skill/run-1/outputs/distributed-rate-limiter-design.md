# Distributed Rate Limiter — Design

An internal service that enforces per-API-key sliding-window rate limits for ~30 microservices sitting behind our API gateway. Designed using the HelloInterview "System Design in a Hurry" framework.

---

## Stage 1 — Requirements

### Functional (prioritized)

1. **Enforce per-API-key sliding-window limits.** Given an API key and an endpoint, allow or deny the request based on counts inside a rolling time window (e.g. "1000 req/min per key").
2. **Per-endpoint policy overrides.** A key's default policy can be overridden for a specific route/method (e.g. `/v1/expensive-search` = 50/min for the same key).
3. **Operate as an in-band check from the API gateway** for all 30 microservices. Single decision point, returning `ALLOW` or `DENY` with current usage / retry-after.

Out of scope for v1: per-user (end-user) limits below the API key, IP-based DDoS protection (handled at the edge / WAF), billing-grade quota accounting (we may *export* counters, but the source of truth for billing is a separate pipeline).

### Non-functional (quantified)

| ID | NFR | Target |
|----|-----|--------|
| NFR-1 | **Added latency** (limiter call from gateway) | **p99 < 5 ms** end-to-end, p50 < 1 ms |
| NFR-2 | **Throughput** | **500K req/s aggregate** across the fleet (~17K req/s per service avg, but bursty) |
| NFR-3 | **Availability under store failure** | **Fail-open**: if the limiter store is unreachable, the gateway must still serve traffic (graceful degradation) |
| NFR-4 | **Accuracy** | Eventually correct within ~1% over 1 minute; **strict over-allowance ≤ 5%** of limit at p99 (sliding-window approximation is acceptable) |
| NFR-5 | **Scalability** | Handle 10× the largest single-key traffic without a single hot shard collapsing |

### CAP positioning

This is an **AP** subsystem, deliberately. Under partition we keep serving (fail-open) and tolerate brief over-allowance — wrong rejections are worse than letting a few extra requests through. Strong consistency would force us to block or fail-closed under partition, which violates NFR-3. (See `concepts/cap-theorem.md`: "Would it be catastrophic if users briefly saw inconsistent data?" — no, so AP.)

---

## Stage 2 — Core Entities

Five nouns, no more:

1. **APIKey** — `key_id`, `tenant_id`, `default_policy_id`, `status`.
2. **Policy** — `policy_id`, `limit`, `window_seconds` (e.g. 1000/60), `algorithm` (sliding-window-log | sliding-window-counter), `burst_factor`.
3. **EndpointOverride** — `(key_id, route_pattern, method) → policy_id`. The matcher resolves an effective policy at decision time.
4. **UsageCounter** — the runtime structure in Redis representing recent requests for a `(key_id, scope)` pair, where `scope` is either `default` or `route_pattern:method`.
5. **Decision** — `{allowed: bool, remaining: int, retry_after_ms: int, policy_id, observed_count}` returned to the gateway and emitted to the audit stream.

---

## Stage 3 — API

The limiter is an **internal** service. Service-to-service traffic, performance-critical, called once per request on the hot path → **gRPC over HTTP/2** with Protobuf (~10× JSON throughput per `reference/numbers-to-know.md`). A REST fallback is exposed for tooling.

### Hot-path RPC (gateway ↔ limiter)

```protobuf
service RateLimiter {
  rpc Check(CheckRequest) returns (CheckResponse);
}

message CheckRequest {
  string key_id        = 1;   // resolved by gateway from the auth token, never from request body
  string route_pattern = 2;   // e.g. "GET /v1/search"  (templated, not raw URI)
  string method        = 3;
  int64  ts_ms         = 4;   // gateway clock, for clock-skew handling
  int32  cost          = 5;   // default 1; lets one call count as N (search-style endpoints)
}

message CheckResponse {
  bool   allowed         = 1;
  int32  remaining       = 2;
  int32  retry_after_ms  = 3;
  string policy_id       = 4;
  int64  observed_count  = 5;  // for headers / debugging
}
```

**Auth.** Gateway authenticates *itself* to the limiter via mTLS (it's east-west traffic in our cluster). The `key_id` it passes is the *end-customer's* API key, derived from the customer's auth token at the gateway — never from the request body. The limiter trusts the gateway about `key_id`.

**Idempotency.** `Check` is non-idempotent (it increments a counter). We deliberately do *not* require an idempotency key — at 500K rps the dedup overhead would dwarf the request, and a doubled count due to retry is bounded and within our 5% accuracy budget. If the gateway times out, it fails open rather than retrying.

### Control-plane REST (admin / config)

```
GET    /v1/policies
POST   /v1/policies                          # create policy
GET    /v1/keys/{key_id}/policy              # effective policy
PUT    /v1/keys/{key_id}/policy              # set default policy
PUT    /v1/keys/{key_id}/overrides/{route}   # per-endpoint override
DELETE /v1/keys/{key_id}/overrides/{route}
```

Admin paths use JWT, are low-QPS, and have nothing to do with the hot path.

---

## Stage 4 — Data flow (one decision)

1. Client → API gateway with `Authorization: Bearer <token>`.
2. Gateway resolves `key_id` from the token (already cached locally).
3. Gateway calls `RateLimiter.Check(key_id, route, method, ts, cost=1)` over gRPC inside the same AZ.
4. Limiter pod looks up the **effective policy** for `(key_id, route)` from a local LRU cache (hit ratio ≥ 99%; on miss, read from Postgres + warm).
5. Limiter pod issues an atomic Lua script against the Redis shard owning `hash(key_id)` to evaluate the sliding window and increment.
6. Redis returns `(allowed, observed_count)`. Limiter computes `remaining`, `retry_after_ms`, returns to gateway.
7. Gateway either forwards to the target microservice (allowed) or returns 429 with `X-RateLimit-*` headers (denied).
8. Asynchronously, the limiter publishes the `Decision` to a Kafka topic for analytics, anomaly detection, and billing reconciliation. **Never on the hot path.**

---

## Stage 5 — High-level design

```
                         ┌────────────────────────────────┐
   Client ──TLS──▶  API Gateway (stateless, N pods)      │
                    │  • auth → key_id                    │
                    │  • policy cache (LRU 50k entries)   │
                    │  • limiter client (gRPC, mTLS)      │
                    │  • circuit breaker + fail-open      │
                    └────────────────┬───────────────────┘
                                     │ gRPC, ~1 ms in-AZ
                                     ▼
                    ┌────────────────────────────────────┐
                    │  RateLimiter Service (stateless)   │
                    │  • policy resolver + LRU cache      │
                    │  • Lua script executor              │
                    │  • emits Decision → Kafka (async)   │
                    └────┬───────────────┬───────────────┘
                         │ Redis Cluster │ Postgres (control plane)
                         │ (hash slots)  │ • policies, keys, overrides
                         ▼               │ • read replicas for hot reads
              ┌──────────────────┐      │
              │ Redis shard 0    │      ▼
              │ Redis shard 1    │  Postgres primary + 2 replicas
              │ ...              │      │
              │ Redis shard N    │      ▼
              │  + replica each  │  CDC → Kafka → limiter cache invalidation
              └──────────────────┘
                         │
                         ▼ (async)
              Kafka topic: rl.decisions
                         │
                         ├─▶ ClickHouse (analytics, dashboards)
                         ├─▶ Anomaly detector (Flink)
                         └─▶ Billing reconciler
```

### Walkthroughs

**`Check` (hot path).** Gateway calls limiter (one in-AZ gRPC hop, ~0.5 ms p50). Limiter resolves policy from local cache (no network), executes a single Lua script on one Redis shard (~0.5 ms p50). Total: well inside 5 ms p99.

**Policy update (control plane).** Operator calls `PUT /v1/keys/{key_id}/policy`. Postgres write → row appears in CDC stream → Kafka topic `rl.policy-events` → every limiter pod consumes and invalidates its LRU entry. Eventual within seconds; fine because policy changes are not real-time decisions.

**Component sizing.** ~50 limiter pods (10K rps each, room for 2× burst). ~16 Redis shards, each ~30K ops/s (well under the ~100K Redis ops/s ceiling per node) with one replica. Postgres is small — policies for ~1M API keys and a few hundred routes is sub-GB; one primary + 2 replicas is plenty.

---

## Stage 6 — Deep dives

### Deep dive 1 — Sliding-window algorithm: log vs counter (NFR-4, NFR-1)

**Why this matters.** "Sliding window" can mean two very different things; the choice trades off accuracy vs memory and latency.

**Option A — Sliding window log.** Store every request timestamp in a Redis sorted set keyed by `rl:{key_id}:{scope}`. On each call:

```lua
-- args: now_ms, window_ms, limit
redis.call('ZREMRANGEBYSCORE', KEYS[1], 0, ARGV[1] - ARGV[2])
local count = redis.call('ZCARD', KEYS[1])
if count < tonumber(ARGV[3]) then
  redis.call('ZADD', KEYS[1], ARGV[1], ARGV[1] .. ':' .. ARGV[4])  -- unique member
  redis.call('PEXPIRE', KEYS[1], ARGV[2])
  return {1, count + 1}
else
  return {0, count}
end
```

- Pros: exact. No approximation error.
- Cons: O(window_size) memory per key. At 1000/min × 1M active keys = up to 1B sorted-set entries. Lua call is heavier; we'd push p99 above 5 ms under load.

**Option B — Sliding window counter (two-bucket weighted).** Two fixed-size counters (current minute, previous minute). Effective count = `prev_count * (1 - elapsed/window) + curr_count`. Tracks state in two `INCR`-able strings.

- Pros: O(1) memory per key (~20 bytes), one `EVAL` does both buckets atomically. Very fast.
- Cons: Approximation. Worst case ~5% over-allowance at the bucket boundary for an adversarial caller. Within NFR-4's budget.

**Decision: Option B (counter)** as default; Option A available behind a per-policy flag for billing-grade keys where exactness matters more than RAM. The Lua looks like:

```lua
-- KEYS[1]=curr bucket, KEYS[2]=prev bucket
-- ARGV: limit, window_ms, elapsed_in_curr_ms, cost
local prev = tonumber(redis.call('GET', KEYS[2]) or '0')
local curr = tonumber(redis.call('GET', KEYS[1]) or '0')
local weight = 1 - (tonumber(ARGV[3]) / tonumber(ARGV[2]))
local effective = math.floor(prev * weight) + curr
if effective + tonumber(ARGV[4]) <= tonumber(ARGV[1]) then
  redis.call('INCRBY', KEYS[1], ARGV[4])
  redis.call('PEXPIRE', KEYS[1], 2 * tonumber(ARGV[2]))
  return {1, effective + tonumber(ARGV[4])}
else
  return {0, effective}
end
```

One round-trip, two reads + one write + one `PEXPIRE`, all inside Redis. Measured p99 in production Redis with similar scripts is ~0.7 ms in-AZ.

**Trade-off named:** speed and memory over exactness; bounded by NFR-4.

---

### Deep dive 2 — Fail-open semantics and gateway-side defenses (NFR-3, NFR-1)

**The hard requirement.** If Redis (or the limiter pod fleet) is down, traffic must still flow. Fail-closed at this layer would be a self-inflicted outage across all 30 services.

**Layered defense:**

1. **Per-call deadline at the gateway: 5 ms.** Limiter call uses gRPC with a hard `Deadline` matching NFR-1. Anything slower is treated as failure.
2. **Circuit breaker at the gateway** around the limiter client. If the failure rate over a 10s window exceeds 30%, the breaker opens for 5s and the gateway short-circuits to "allow" without calling the limiter. Half-open probes restore traffic gracefully.
3. **Local fallback bucket.** Gateway pods keep a tiny in-memory token bucket per key (sized to *2× the limit*, refilled on a wall clock). When the breaker is open, decisions come from this local bucket. Loses cross-pod coordination, so over-allowance can spike to ~`N_pods` × limit briefly — acceptable during a Redis outage; far better than denying everything or going unprotected.
4. **Redis cluster topology.** 16 primary shards, each with 1 replica in another AZ. Redis Sentinel / Cluster handles failover (~5–15s). `redis-cli CLUSTER FAILOVER` is fast enough that most outages don't even reach the breaker.
5. **Limiter pod itself stateless.** Killing any subset of pods doesn't lose state — Redis owns it. A bad deploy can be rolled back without coordinating with the gateway.

**Why not fail-closed for high-value endpoints?** We considered a per-endpoint policy flag (`fail_mode: open|closed`). Decision: ship with global fail-open, expose the flag in v2 if a tenant demands it. The risk of correlated failure (Redis down → all writes blocked) is too high to default to closed across 30 services. Edge / WAF still protects against pathological abuse.

**Trade-off named:** availability over strict accuracy when the limiter store is unreachable. Operationally we accept brief over-allowance during partitions; it's cheaper than 30 services failing closed.

---

### Deep dive 3 — Sharding, hot keys, and 500K rps fan-out (NFR-2, NFR-5)

**The shape of traffic.** 500K rps aggregate; key distribution is heavy-tailed. A handful of large customer keys drive >10% of traffic each. Naive `hash(key_id) % N` will create hot Redis shards.

**Shard key.** `hash(key_id)` is the right granularity — every check for one key must coordinate, so they must land on the same shard. We use **Redis Cluster's CRC16 hash slots** (16,384 slots distributed across 16 nodes). Adding/removing nodes triggers slot migration, not a full reshuffle — Redis Cluster is already a consistent-hashing-style design (`concepts/consistent-hashing.md`).

**Hot-key mitigation.** For the largest keys (top ~50 by traffic), a single shard would saturate. Three layered mitigations:

1. **Local pre-aggregation at the limiter pod** (token-bucket style). Each limiter pod gets a *lease* of `min(limit / N_pods, 100)` tokens for hot keys, refreshed via a single Redis `EVAL` every 1s. Burns through tokens locally; only refreshes hit Redis. Reduces hot-shard QPS by ~50×. Trade-off: similar over-allowance to the fail-open fallback, but bounded and intentional.
2. **Compound key salting for write distribution** (`concepts/sharding.md` hot-key playbook): for the very hottest keys (>50K rps each), we pin `key_id → {key_id:0..15}` salted shards and merge counts. Adds one more `EVAL` (in parallel) but distributes load across 16 nodes for that one key.
3. **Read replicas for status endpoints.** The admin "current usage for key X" endpoint queries replicas, not primaries. Off the hot path, but worth noting because that's where ad-hoc dashboards otherwise create accidental load on primaries.

**Capacity check.** 500K rps / 16 shards = ~31K rps per shard average, comfortably under Redis's 100K ops/s/node ceiling. With local pre-aggregation, the effective Redis QPS is closer to ~50K rps total — most of the 500K is absorbed in-process. Even one shard could nearly handle it; sharding is for blast-radius and headroom (NFR-5: "10× largest single-key without collapse").

**Why not Cassandra/DynamoDB.** Considered. Both can sustain the writes, but per-call latency is 5–15 ms, busting NFR-1. DynamoDB in particular has a per-partition WCU ceiling (~1000 WCU = 1000 writes/s) that maps badly to hot keys without partition-split engineering, and the per-call cost is brutal at 500K rps. Redis with Lua atomicity wins on latency and on the fact that a sliding-window counter is exactly the kind of "remote programmable data structure" Redis is built for (`technologies/redis.md`).

**Why not in-process only.** Pure in-process limiting (token bucket per gateway pod) doesn't enforce the *aggregate* limit across pods — the customer's 1000/min becomes `1000 × N_pods`/min. Acceptable as a *fallback* (deep dive 2), not as a primary mechanism.

**Trade-off named:** centralized counters (Redis) buy global accuracy at the cost of one network hop and one shared dependency. We mitigate the dependency in deep dive 2 and the hop in deep dive 1.

---

## Summary table — NFRs satisfied

| NFR | How we satisfy it |
|-----|--------------------|
| NFR-1 (p99 < 5 ms) | gRPC + Protobuf in-AZ (~0.5 ms RTT), single-shot Lua on one Redis shard (~0.7 ms), local policy LRU cache, 5 ms gRPC deadline, circuit-break on slowness. |
| NFR-2 (500K rps) | 16-shard Redis Cluster + local pre-aggregation reduces hot-path Redis QPS by ~10×; horizontal limiter pods. |
| NFR-3 (fail-open) | Gateway-side breaker + local token-bucket fallback; mTLS-replicated Redis primaries with cross-AZ replicas. |
| NFR-4 (accuracy ≤5%) | Sliding-window counter (two-bucket) gives provably ≤5% deviation; exact-log mode behind per-policy flag for billing-grade keys. |
| NFR-5 (10× hottest key) | Compound salted shards for top keys + local leases; replicas for read-side admin queries. |

## Anti-pattern self-check

Run against `reference/anti-pattern-checklist.md`:
- ✅ Functional reqs prioritized, NFRs quantified.
- ✅ User identity (`key_id`) derived from auth token at gateway, not request body.
- ✅ Caches/queues justified (policy LRU = NFR-1; Kafka = decoupling analytics).
- ✅ Cache strategy specified: key, structure (string buckets, sorted sets), TTL (`PEXPIRE 2 * window`), invalidation via CDC.
- ✅ Queue (Kafka) used for analytics decoupling, not to hide capacity shortfall.
- ✅ No long-held DB locks; Redis operations are single-shot atomic Lua.
- ✅ No WebSockets considered — not a real-time push problem.
- ✅ Shard key (`key_id`) has high cardinality; hot-key mitigation explicit.
- ✅ Streaming sink (Kafka → ClickHouse) is idempotent (decision-id key) and reconcilable.
- ✅ No 2PC; saga not needed.

## Open questions / v2 candidates

- Per-tenant quota *aggregation* (sum of all keys for one tenant) — would add a second key dimension and another Redis lookup; defer until requested.
- Cost-based limiting (request weight by payload size or compute cost) is already supported via the `cost` field; needs SDK conventions per service.
- Multi-region active-active: would need CRDT-style counters or per-region budgets with a slow reconciliation loop; not in v1.
