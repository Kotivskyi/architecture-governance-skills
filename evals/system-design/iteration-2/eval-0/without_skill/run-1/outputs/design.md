# Distributed Rate Limiter — Internal Service Design

**Status:** Draft v1
**Audience:** Platform engineering, API gateway team, SRE
**Scope:** Internal rate-limiting service shared by ~30 microservices behind the API gateway.

---

## 1. Requirements

### 1.1 Functional

| # | Requirement | Notes |
|---|-------------|-------|
| F1 | Per-API-key limits, e.g. `1000 req/min` per key. | Default tier exists; tiers may differ (free/pro/enterprise). |
| F2 | Per-endpoint overrides. | A `(api_key, route)` pair may have a stricter or looser limit than the key default. Route is the gateway's normalized route template, e.g. `POST /v1/search`. |
| F3 | Sliding-window semantics. | No "burst at minute boundary" artifact. Decision must reflect requests in the trailing window, not a fixed wall-clock bucket. |
| F4 | Decision API: gateway calls the limiter on every request, gets allow/deny + metadata. | Sync, in-band call from the gateway. |
| F5 | Limit configuration is dynamic. | Operators change limits without redeploy; new keys/routes propagate within seconds. |
| F6 | Standard response headers. | `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset`, `Retry-After`. |

### 1.2 Non-Functional

| # | Requirement | Target |
|---|-------------|--------|
| N1 | p99 latency added to gateway | **< 5 ms** end-to-end (gateway call → decision). |
| N2 | Fail-open on store outage | If Redis/limiter store is unreachable, allow traffic. Never block customer requests on our infra. |
| N3 | Aggregate throughput | **500K req/s** sustained, ~1M req/s peak headroom. |
| N4 | Availability | 99.95% for the limiter decision path. Fail-open absorbs the rest. |
| N5 | Accuracy | Within ±1% of true sliding-window count under steady state; small over-counting at boundary is acceptable. |
| N6 | Multi-AZ | Survive single-AZ outage with no manual intervention. |

### 1.3 Out of scope (v1)

- Cross-region active-active limits (single region; we'll discuss).
- DDoS / L4 mitigation (handled upstream by edge / WAF).
- Quota / billing-grade exact counting (handled by metering pipeline, not this service).

### 1.4 Key assumptions

- 500K req/s aggregate ÷ ~30 services means ~17K req/s average per service, with skew.
- Active API keys at any moment: ~500K. Total keys in catalog: ~10M.
- Distinct `(key, route)` pairs queried/min: ~2M.
- Region-local decision is acceptable; per-region quotas are independent (documented).
- Gateway and limiter live in the same region/VPC; intra-AZ RTT ~0.3 ms, cross-AZ ~1–2 ms.

---

## 2. Core Entities

```
RateLimitPolicy
  policy_id           uuid
  scope               enum { KEY_DEFAULT, KEY_ROUTE_OVERRIDE, ROUTE_DEFAULT, TIER_DEFAULT }
  api_key_id          string?      // null when scope=ROUTE_DEFAULT or TIER_DEFAULT
  route               string?      // e.g. "POST /v1/search"; null when scope=KEY_DEFAULT
  tier                string?      // "free" | "pro" | "enterprise"; null otherwise
  limit               int          // requests
  window_seconds      int          // e.g. 60
  algorithm           enum { SLIDING_WINDOW_LOG, SLIDING_WINDOW_COUNTER }
  priority            int          // higher wins on conflict
  updated_at          timestamp

ApiKey
  api_key_id          string
  tier                string
  enabled             bool

Counter   // Redis-resident, ephemeral
  key                 = "rl:{api_key_id}:{route}"   or   "rl:{api_key_id}:*"
  window_state        // depends on algorithm (see deep dive)
  ttl                 = 2 * window_seconds

Decision   // returned to gateway
  allowed             bool
  limit               int
  remaining           int
  reset_at            epoch_ms
  retry_after_ms      int?
  policy_id           uuid
```

**Resolution order** when a request arrives for `(api_key, route)`:
1. `(api_key, route)` override → if present, use it.
2. `(api_key, *)` key default → if present, use it.
3. `(tier, route)` route override for the key's tier.
4. `(tier, *)` tier default.
5. Hardcoded global default (e.g. 100 req/min) — last resort.

This is computed once and cached in the SDK/sidecar (see HLD).

---

## 3. API

### 3.1 Decision RPC (gateway → limiter)

gRPC over HTTP/2, protobuf. gRPC chosen over REST for: persistent connections (avoid TCP/TLS handshake on every call), binary framing, lower CPU and tail latency.

```proto
service RateLimiter {
  rpc Check(CheckRequest) returns (CheckResponse);
  rpc CheckBatch(CheckBatchRequest) returns (CheckBatchResponse);  // future, for fan-out reduction
}

message CheckRequest {
  string api_key_id = 1;
  string route      = 2;          // normalized template
  int32  cost       = 3;          // default 1; supports weighted requests
  string request_id = 4;          // for idempotent retries inside the same window
  int64  client_ts_ms = 5;        // gateway clock
}

message CheckResponse {
  bool   allowed         = 1;
  int32  limit           = 2;
  int32  remaining       = 3;
  int64  reset_at_ms     = 4;
  int32  retry_after_ms  = 5;
  string policy_id       = 6;
  Status store_status    = 7;     // OK | DEGRADED | FAIL_OPEN
}
```

**Semantics:** `Check` both *evaluates* and *consumes* atomically when `allowed=true`. If `allowed=false`, no quota is consumed. This avoids the read-modify-write race that a separate `peek`/`consume` API would introduce.

### 3.2 Admin API (control plane)

REST + JSON, behind internal auth. Low-RPS; not on hot path.

```
POST   /v1/policies                 create
PUT    /v1/policies/{id}            update
DELETE /v1/policies/{id}
GET    /v1/policies?api_key_id=...&route=...
GET    /v1/policies/effective?api_key_id=...&route=...   // shows resolved policy
```

Mutations write to the **policy store** (Postgres) and publish a change event to a **policy bus** (Redis pub/sub or Kafka topic) so SDKs/sidecars refresh their caches.

---

## 4. High-Level Design

```
                  ┌──────────────────────────────────────────────────────────────────┐
                  │                        API Gateway fleet                          │
                  │   (Envoy / Kong / in-house) — ~30 services live behind it         │
                  │                                                                   │
                  │   ┌────────────────────────┐                                      │
                  │   │  RateLimiter SDK        │  in-process, Go/Java/Rust          │
                  │   │  - policy cache (LRU)   │  - local counter shard             │
                  │   │  - circuit breaker      │  - pre-resolves (key,route)→policy │
                  │   └──────────┬──────────────┘                                    │
                  └──────────────┼───────────────────────────────────────────────────┘
                                 │ gRPC, persistent conn, p99 < 2 ms intra-AZ
                                 ▼
                  ┌──────────────────────────────────────────────────────────────────┐
                  │             RateLimiter Service (stateless)                       │
                  │   - 12–20 pods per AZ, 3 AZs                                      │
                  │   - consistent-hash on api_key_id → owns the Redis shard call    │
                  │   - executes Lua script atomically on Redis                      │
                  │   - circuit breaker → fail-open                                   │
                  └──────────────┬──────────────────────────────────────┬────────────┘
                                 │                                       │
                                 ▼                                       ▼
                  ┌─────────────────────────┐               ┌────────────────────────┐
                  │  Redis Cluster          │               │  Policy store          │
                  │  (counter store)        │               │  Postgres (writes)     │
                  │  - 24 shards, 3 AZs     │               │  + read replicas       │
                  │  - in-memory, AOF off   │               │  + Redis pub/sub bus   │
                  │  - Lua: sliding window  │               │  for cache invalidation│
                  └─────────────────────────┘               └────────────────────────┘
                                 ▲
                                 │ async metrics
                  ┌──────────────┴────────────┐
                  │  Telemetry / Prometheus    │
                  │  + audit log (Kafka → S3)  │
                  └────────────────────────────┘
```

### 4.1 Request path (happy case)

1. Gateway receives a request, extracts `api_key_id` and normalized `route`.
2. Gateway calls `sdk.Check(api_key_id, route)` — in-process.
3. SDK looks up policy in local LRU cache (TTL 30 s, refresh-ahead). Cache miss → async fetch from limiter service `/v1/policies/effective`, fall back to global default for this request.
4. SDK calls limiter service via gRPC over a long-lived connection. Connection pool is keepalive; sized per-shard.
5. Limiter service hashes `api_key_id` to choose the Redis shard, runs the sliding-window Lua script, returns the decision.
6. Gateway emits `X-RateLimit-*` headers and either forwards the request or returns `429`.

End-to-end target: gateway-side overhead **< 5 ms p99**, of which:
- SDK + serialization: ~0.3 ms
- gRPC RTT to limiter pod (same AZ): ~0.7 ms
- Limiter → Redis Lua (same AZ): ~0.8 ms
- Slack budget: ~3 ms for GC/scheduling/jitter.

### 4.2 Why a service AND an SDK (not just one)

- **SDK only** would mean each gateway pod talks to Redis directly. Redis client connection storm with hundreds of pods × 24 shards = thousands of connections per shard. Limits Redis horizontal scaling.
- **Service only** would add an extra hop's serialization/circuit-breaker/policy-cache logic in a remote pod, costing latency and making fail-open harder to coordinate.
- **Both:** SDK does policy resolution + cache + fail-open; service multiplexes connections to Redis and centralizes the Lua/algorithm logic.

### 4.3 Capacity

500K req/s ÷ 24 Redis shards = ~21K req/s per shard. A single Redis 7 node handles 80–150K ops/s for our Lua script size (measured ~30 µs/op), so we're at ~15–25% utilization with significant headroom for hot keys. Limiter service: 500K req/s ÷ ~25K rps/pod (Go service, gRPC) ≈ **20 pods/AZ × 3 AZs = 60 pods**, with HPA on CPU.

### 4.4 Fail-open behavior (N2)

Three failure layers, each with its own breaker:

1. **Redis call timeout** (e.g. 5 ms): limiter service treats it as "store unavailable", returns `allowed=true, store_status=DEGRADED`, increments a `rl_store_fail_open_total` counter.
2. **Limiter service unreachable** from SDK (gRPC error / deadline): SDK opens its breaker for that pod, retries on another, and if all pods in the AZ fail, returns `allowed=true, store_status=FAIL_OPEN`. Default deadline: 8 ms.
3. **Cascading**: at >X% fail-open rate over 30 s, alert SRE; at >50%, push runbook automation to scale Redis or roll the limiter.

Fail-open is the default. We never queue requests waiting for the limiter — that would violate N1.

---

## 5. Deep Dives

### 5.1 Sliding-window algorithm: how, exactly?

Two viable approaches. We pick **sliding-window counter (weighted two-bucket)** as default; offer **sliding-window log** as opt-in for low-volume keys needing exactness.

#### Option A — Sliding-window log (per-request timestamps)
- `ZADD key now now`, then `ZREMRANGEBYSCORE key 0 now-window`, then `ZCARD key`.
- **Exact**, but memory is O(limit) per key and CPU is O(log N) per request. For a 100K-rpm key, that's 100K Redis sorted-set entries per minute per key. Doesn't scale to 500K aggregate rps.

#### Option B — Sliding-window counter (chosen default)
- Two adjacent fixed buckets of length `W`. For window `[now-W, now]`:
  ```
  count = current_bucket * (elapsed_in_current / W)? — no, the standard formulation is:
  count = previous_bucket * ((W - elapsed_in_current) / W) + current_bucket
  ```
  i.e. weight the previous bucket by the fraction of the trailing window it still covers, plus everything in the current bucket.
- **Memory:** O(1) per key (two integers + a timestamp). Fits 500K active keys in <100 MB per Redis shard.
- **Accuracy:** Within ~0.7% of true sliding window for uniform traffic, ~5% worst case for bursty traffic at bucket boundaries — acceptable per N5.
- **Atomicity:** all done in one Lua script (single-threaded on Redis, no race).

Lua script (sketch):
```lua
-- KEYS[1] = "rl:{key}:{route}"
-- ARGV   = now_ms, window_ms, limit, cost
local now    = tonumber(ARGV[1])
local window = tonumber(ARGV[2])
local limit  = tonumber(ARGV[3])
local cost   = tonumber(ARGV[4])

local bucket_size = window
local cur_bucket  = math.floor(now / bucket_size)
local prev_bucket = cur_bucket - 1

local data = redis.call('HMGET', KEYS[1], 'cur_b', 'cur_c', 'prev_c')
local stored_cur_b = tonumber(data[1]) or cur_bucket
local cur_c        = tonumber(data[2]) or 0
local prev_c       = tonumber(data[3]) or 0

if stored_cur_b ~= cur_bucket then
  -- bucket rolled
  if stored_cur_b == cur_bucket - 1 then
    prev_c = cur_c
  else
    prev_c = 0
  end
  cur_c = 0
end

local elapsed = now - cur_bucket * bucket_size
local weight  = (bucket_size - elapsed) / bucket_size
local effective = math.floor(prev_c * weight) + cur_c

if effective + cost > limit then
  return {0, limit, math.max(0, limit - effective), (cur_bucket + 1) * bucket_size}
end

cur_c = cur_c + cost
redis.call('HMSET', KEYS[1], 'cur_b', cur_bucket, 'cur_c', cur_c, 'prev_c', prev_c)
redis.call('PEXPIRE', KEYS[1], window * 2)
return {1, limit, limit - (effective + cost), (cur_bucket + 1) * bucket_size}
```

**Trade-off accepted:** small over-counting in pathological burst patterns. We document this and offer the log algorithm for keys where exactness matters (e.g. high-tier customers with low limits).

#### Why not token bucket?
- Token bucket gives smooth refill and burst capacity, which is great, but the spec asked for sliding window. Token bucket also requires per-request timestamp diffing; same Redis Lua complexity, slightly different math. We could expose token-bucket as a third algorithm later.

#### Why not local-only counters with periodic sync?
- "Global cells" pattern (each gateway pod owns a slice of the budget, syncs every N ms) reduces Redis traffic 10×. But: it's much harder to enforce strict per-minute limits across an uneven fleet, and the accuracy degrades when traffic is skewed to a few pods. We rejected it for v1 but can add it as an optimization for very hot keys (see 5.3).

---

### 5.2 Hitting < 5 ms p99 — where the budget actually goes

p99 latency is killed by tails, not averages. Concrete techniques:

**1. Co-locate by AZ, not just region.**
The SDK pins gRPC connections to limiter pods in the *same AZ*. Cross-AZ adds ~1–2 ms one-way and is the #1 tail offender. Use Envoy/xDS or service-mesh locality-weighted load balancing. Cross-AZ is allowed only as a fallback when the local AZ has no healthy pods.

**2. Persistent connections + HTTP/2 multiplexing.**
gRPC over a connection pool (e.g. 4–8 conns per limiter pod) avoids TLS handshake (~5–20 ms) on every call. Keepalive pings every 30 s.

**3. Tight deadlines, hedged on errors only.**
- gRPC deadline: 8 ms (gives slack over the 5 ms goal).
- Redis call: `PCALL` with 5 ms timeout.
- We do **not** hedge on success path (would 2× Redis load). We hedge only on connect errors / circuit-half-open.

**4. Avoid GC / runtime jitter on hot path.**
- Limiter service in Go with `GOGC=200` and pre-allocated buffer pools, or in Rust if we have the team. JVM is workable with G1/ZGC but harder to tune.
- No reflection-based serialization on hot path — generated protobuf code only.

**5. Redis pinned to dedicated nodes, no AOF fsync.**
- AOF off (or `appendfsync no`). RDB snapshots disabled on the counter cluster. Counters are ephemeral; durability is not a requirement (TTL is 2× window anyway). This removes fsync stalls (often 1–10 ms tails).
- Persistence is for the **policy store**, which is on Postgres — completely separate from the counter cluster.
- TCP_NODELAY on, kernel tuned (`net.core.somaxconn`, `tcp_tw_reuse`).

**6. Hot-key short-circuit.**
- If the limiter service has seen a key over its limit within the last 100 ms (in-process bloom-filter-ish cache), it returns `denied` without going to Redis. Saves Redis round-trip for misbehaving clients (which are typically the ones generating spike load).

**7. Measure tail, not mean.**
- Latency SLI: p99 of `Check` over 1-minute window, per limiter pod.
- Bake load tests into CI: a synthetic 50K-rps test must hit < 4 ms p99 on a single pod or it doesn't merge.

#### Latency budget table

| Stage | p50 (ms) | p99 (ms) |
|---|---|---|
| SDK in-process (cache hit + serialize) | 0.05 | 0.3 |
| TCP/gRPC to limiter, same AZ | 0.3 | 0.8 |
| Limiter pod CPU (parse, hash, dispatch) | 0.1 | 0.4 |
| Redis Lua exec (incl. RTT same AZ) | 0.4 | 1.2 |
| Limiter pod response | 0.1 | 0.3 |
| **Total** | **~0.95** | **~3.0** |

Leaves ~2 ms of GC/scheduler jitter headroom against the 5 ms target.

---

### 5.3 Scale to 500K rps and hot keys

#### Sharding the counter store

- **Redis Cluster mode** with 24 shards (primary + 1 replica each, replicas in different AZs). Hash slot is computed on the **api_key_id** — *not* on `(api_key_id, route)`. Why: a single key's traffic across routes co-locates on one shard, which gives better cache locality and lets us evaluate the key-default policy on the same shard without cross-slot ops. Trade-off: a celebrity API key's load all hits one shard.
- We do **not** use Redis MULTI/transactions across keys; everything is one Lua script on one slot.
- Replicas are **read-only standby**; we don't read from replicas (would lose linearizability of the counter). They exist for failover only.

#### Hot-key mitigation

A single API key with 50K rps would saturate one Redis shard (~30% of its capacity, fine), but if we have a few of them all on the same shard it's a problem. Mitigations, in order:

1. **Detect** hot keys via streaming top-K (Count-Min Sketch in the limiter service, refreshed every second).
2. **Local cell sharing for hot keys only.** When a key is identified as "hot" (>5K rps for >5s), the limiter service switches that key to a *distributed cell* mode:
   - The global limit `L` is split into `n` cells, one per limiter pod that's seeing the key.
   - Each pod enforces `L/n` locally with an atomic counter.
   - Pods reconcile with Redis once every 250 ms, redistributing unused budget.
   - Loses some accuracy (±5% under skew) but cuts Redis ops on that key by 100–1000×.
3. **Sub-sharding by route** as a fallback: if the single key remains too hot, key-route pairs get their own slot via a different hash. We avoid this by default because it breaks the key-default policy lookup atomicity.

#### Connection topology

- Limiter pods → Redis: each limiter pod opens 1 connection per Redis primary (24 conns/pod). With 60 pods that's 60 conns per Redis primary — well within Redis's comfortable range (it can do thousands).
- Gateway SDK → limiter: 4 conns × ~10 limiter pods in-AZ = ~40 conns per gateway pod. Manageable.
- Without the limiter service in the middle, we'd have ~hundreds of gateway pods × 24 shards ≈ thousands of conns per shard. The middle tier is partly justified by this.

#### Failover

- **Redis primary loss:** Sentinel/Cluster auto-promotes replica. ~5–15 s window where some shard slots return errors → limiter fails-open for those slots. Acceptable per N2.
- **Limiter pod loss:** SDK retries another pod; gRPC client-side LB handles this in <100 ms.
- **AZ loss:** locality LB routes to next-nearest AZ; latency rises by ~1 ms but service stays up. Redis Cluster keeps quorum across the remaining 2 AZs.
- **Whole region:** out of scope (v1). Per-region quotas are independent; cross-region active-active is a v2 conversation involving CRDT counters or Cassandra LWT, both with worse latency.

#### Cost / capacity numbers

- Redis: 24 primary + 24 replica = 48 nodes. At `cache.r6g.xlarge` (~32 GB, 4 vCPU, AWS on-demand ~$0.40/hr) = ~$14K/mo.
- Limiter service: 60 pods × ~1 vCPU avg = 60 vCPU = ~$3K/mo on EKS.
- Postgres policy store: small; ~$500/mo.
- Total infra: well under $20K/mo for 500K rps. Cheap relative to the fleet it protects.

---

## 6. Operational concerns (brief)

- **Observability:** RED metrics per pod and per shard; histograms for `Check` latency; counters for `allowed`, `denied`, `fail_open`. Distributed tracing (OpenTelemetry) on a 1% sample with 100% sample on `denied` and `fail_open` for debuggability.
- **Audit log:** all `denied` decisions emitted to Kafka → S3 (async, off hot path). Used by support to explain to customers why they got 429s.
- **Config rollout:** policy changes are CRDTs in Postgres with a version number; limiter service polls every 5 s and also subscribes to a pub/sub bus for fast invalidation. Bad config is reverted by lowering the version number; we keep the last 100 versions.
- **Testing:** load test suite hitting 600K rps in staging weekly; chaos test that kills a Redis primary and verifies fail-open + recovery.
- **Security:** mTLS between gateway and limiter; admin API behind SSO + audit log.

---

## 7. Trade-offs called out

| Choice | Alternative | Why we picked this |
|---|---|---|
| Sliding-window counter (2-bucket weighted) | Sliding-window log (exact) | Constant memory and Redis ops; ~1% accuracy loss is acceptable. Log offered as opt-in. |
| Redis Cluster | DynamoDB / ScyllaDB / in-memory custom | Redis Lua is single-threaded → free atomicity; latency profile is best-in-class for this op shape; team already operates Redis. DynamoDB conditional updates are 5–10 ms p99 — too slow. |
| Hash by `api_key_id` only | Hash by `(api_key_id, route)` | Co-locates a key's policy hierarchy on one slot; simpler atomic decisions. Cost: hot-key risk mitigated by cell sharing. |
| SDK + service tier | SDK only / service only | SDK keeps fail-open and policy cache local for latency; service multiplexes Redis connections and centralizes algorithm changes. |
| Fail-open on store outage | Fail-closed | Spec requires it; correct for a non-billing limiter. We protect the platform with separate L4 limits at the edge. |
| gRPC | REST/JSON | Persistent conn, lower CPU, better tail latency. |
| Single-region quotas | Cross-region active-active | v1 scope; CRDT counters add latency and complexity not justified by current traffic shape. |

---

## 8. Open questions for review

1. Do any callers need **strict** sliding-window accuracy (e.g. compliance-driven limits)? If yes, we route those keys to the log algorithm.
2. Should we expose a **batch Check** RPC for endpoints that fan-out internally (e.g. graph queries that hit 10 services)? Reduces RPC overhead but makes fail-open semantics fuzzier.
3. Cross-region: when do we expect to need it? Affects whether v1 should leave hooks for it.
4. What's the policy on **soft limits** (warn-only) vs hard 429s? The design supports it (a `mode` field on policies) but we haven't surfaced it in §3 — confirm we want it in v1.
