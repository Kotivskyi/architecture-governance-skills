# Distributed Rate Limiter — Internal Service Design

Audience: platform/infra team. Reviewer-friendly walkthrough following the HelloInterview "System Design in a Hurry" 4-stage framework (Requirements → Core Entities → API → HLD → Deep Dives).

---

## 1. Requirements

### 1.1 Functional (in priority order)

1. **Per-API-key rate limits.** Operators configure a quota of the form "N requests per W seconds" against an API key (e.g., `1000 req / 60 s`).
2. **Per-endpoint overrides.** A specific `(api_key, route)` pair may carry a tighter or looser limit than the key-level default. Most specific match wins.
3. **Sliding-window evaluation.** No fixed-window edge bursts (the "2x at the boundary" classic). At any instant, the count of requests over the last W seconds is what's checked against the limit.

Out of scope (called out so the design isn't padded):

- Quota CRUD UI (assume a control plane exists; we expose only the read/decision path here).
- Per-user / per-IP limits (future; same primitives extend trivially).
- Billing / metering reconciliation.

### 1.2 Non-functional (quantified)

| NFR | Target | Why it shapes the design |
|---|---|---|
| **Latency** | < 5 ms p99 added by the limiter on the hot path | Forces in-region, in-memory store; rules out any DB hop. Forces a *local* check before any network call where possible. |
| **Availability / fail mode** | Fail-open if the store is unreachable; SLO 99.95% for "decision returned within budget" | The limiter must never take the gateway down. A circuit breaker plus local fallback is mandatory. |
| **Throughput** | 500K req/s aggregate across the fleet, headroom to 1M | Drives sharding strategy on the store and the choice between a sidecar/library vs. a centralized service. |
| **Accuracy** | "Approximately correct." ±5% over-allow tolerable during failover; under-allow (false 429) tolerable up to 1% | Lets us cache decisions locally and skip cross-region coordination. |
| **Consistency** | Eventually consistent across regions for quotas; per-region authoritative for counters | We're an AP system on the data plane. Strong consistency on the *config* (quotas) is fine because it's read-mostly. |

CAP positioning: **AP**. A rate limiter that goes CP and refuses traffic during a partition is worse than one that fails open.

---

## 2. Core Entities

Five well-named nouns. Everything in the design is one of these.

1. **Quota** — the rule. `{ scope: api_key | (api_key, route), limit: int, window_seconds: int, action: throttle | log_only }`. Versioned. Stored in the control plane (Postgres) and pushed to the data plane.
2. **Subject** — what is being limited. The composite key `(api_key, route?)`. The hash of this string is the shard key for the counter store.
3. **Counter** — the time-stamped record of requests for a Subject. Realized as a Redis sorted set per Subject for sliding-window accuracy (see deep dive §6.1).
4. **Decision** — `{ allowed: bool, remaining: int, retry_after_ms: int, quota_version: int }`. What the client gets back. The shape lets the caller emit the standard `RateLimit-*` and `Retry-After` headers.
5. **Token Bucket** (local) — a per-process in-memory bucket used by the SDK for the local fast path. Synchronizes against the central counter on a cadence (see §6.2).

---

## 3. API

The limiter is an **internal service**, called primarily from API gateway plugins and from a thin client SDK embedded in each of the ~30 microservices. gRPC over HTTP/2 with Protobuf — ~10x throughput of JSON-over-HTTP and the SDK can keep persistent multiplexed connections.

### 3.1 Decision RPC (hot path)

```proto
rpc Check(CheckRequest) returns (CheckResponse);

message CheckRequest {
  string api_key = 1;       // identity comes from the gateway's auth layer, NOT the request body
  string route   = 2;       // canonicalized: "GET /v1/orders/:id"
  uint32 cost    = 3;       // default 1; allows weighted endpoints
  string request_id = 4;    // for dedupe / debug only
}

message CheckResponse {
  bool   allowed       = 1;
  uint32 remaining     = 2;
  uint32 limit         = 3;
  uint32 retry_after_ms = 4;
  uint64 quota_version = 5;
}
```

Notes:
- `api_key` is **derived from the gateway's verified auth context**, never trusted from a header on the upstream client request without verification. Standard "don't take identity from the body" rule.
- `cost` lets a heavy endpoint count as N tokens against the same bucket without needing a separate quota.
- The call is idempotent in the *advisory* sense: re-calling with the same `request_id` within a short window returns the cached decision (avoids double-decrementing on gateway retries). Implemented as a 1-second LRU keyed by `request_id` in the SDK.

### 3.2 Quota management (control plane, low traffic)

```
POST   /v1/quotas                    # create
PUT    /v1/quotas/{id}               # update (bumps version)
DELETE /v1/quotas/{id}
GET    /v1/quotas?api_key=...        # list / inspect
```

REST + JSON here is fine; this path sees < 10 req/s.

### 3.3 Health / observability

```
GET /v1/health        # liveness
GET /v1/ready         # readiness (checks Redis cluster reachability)
```

---

## 4. High-Level Design

```
                                    ┌────────────────────┐
                                    │ Quota Control Plane│
                                    │ (Postgres + admin) │
                                    └─────────┬──────────┘
                                              │ change-feed
                                              ▼
                                    ┌────────────────────┐
                                    │ Quota Pub/Sub      │ (Redis Pub/Sub or
                                    │ (broadcast topic)  │  Kafka compacted)
                                    └─────────┬──────────┘
                                              │ push updates
                ┌─────────────────────────────┼─────────────────────────────┐
                │                             │                             │
                ▼                             ▼                             ▼
    ┌────────────────────┐        ┌────────────────────┐        ┌────────────────────┐
    │ API Gateway pod    │        │ API Gateway pod    │   ...  │ Microservice pod   │
    │  + RL plugin (SDK) │        │  + RL plugin (SDK) │        │  + RL SDK          │
    │  - Local quota cache│       │  - Local quota cache│       │                    │
    │  - Local token bkt │        │  - Local token bkt │        │                    │
    └─────────┬──────────┘        └─────────┬──────────┘        └─────────┬──────────┘
              │ gRPC Check (only when local bucket says "consult")        │
              └──────────────────────────────┼──────────────────────────────┘
                                             ▼
                                ┌──────────────────────────┐
                                │ Rate-Limiter Service     │  (stateless, k8s deployment,
                                │  (gRPC, ~20 pods)        │   horizontally scaled)
                                └────────────┬─────────────┘
                                             │ ZADD / ZREMRANGEBYSCORE / ZCARD (Lua)
                                             ▼
                              ┌─────────────────────────────────┐
                              │ Redis Cluster                   │
                              │ (16 shards, 3 replicas each,    │
                              │  consistent-hash on subject)    │
                              └─────────────────────────────────┘
```

### 4.1 Walking through `Check`

1. Caller (gateway plugin or service SDK) builds a `CheckRequest`.
2. **SDK local fast path.** SDK looks up the local **token bucket** for `(api_key, route)` keyed against the cached quota. If the bucket has tokens *and* the bucket isn't due for sync, decrement locally and return `allowed=true` immediately. **This is what hits the < 5 ms p99 budget on the common case.** No network hop at all.
3. **Sync path.** If the bucket is empty *or* the periodic sync window has elapsed (default 100 ms), the SDK issues a gRPC `Check` to the rate-limiter service with the accumulated cost since last sync.
4. **RL service** computes the subject key, hashes to a Redis shard, runs an atomic Lua script that:
   - drops entries older than `now - W` from the sorted set,
   - reads the count,
   - if count + cost ≤ limit, `ZADD now request_id` and return `allowed=true, remaining=limit-count-cost`,
   - else return `allowed=false, retry_after_ms`.
5. RL service returns the `Decision`. SDK refreshes the local bucket (sets remaining + a TTL until next sync).
6. Caller emits `RateLimit-*` headers and either forwards the request or returns 429.

### 4.2 Walking through Quota update

1. Operator hits `PUT /v1/quotas/{id}` on the control plane.
2. Control plane writes Postgres, bumps `quota_version`, and publishes the new quota to the broadcast topic.
3. Every SDK and RL service pod consumes the topic and updates its local quota cache. Convergence target: < 1 second across the fleet.
4. The next `Check` against that subject uses the new version. The sorted-set Counter doesn't need to be rebuilt — only the threshold changed.

### 4.3 Why this shape

- **Why a service + SDK, not a pure sidecar?** A pure sidecar (Envoy + ext_authz to a local rate-limit service) is an option and is the pattern at Lyft (RateLimit). But we have ~30 microservices with mixed runtimes; an in-process SDK reuses each service's existing RPC plumbing and avoids forcing every team onto Envoy. The central RL service exists so the SDK isn't doing cross-shard Redis math itself, and so the Lua script lives in one place.
- **Why Redis, not DynamoDB or a relational store?** Sliding-window decisions need ~1 ms p99. Postgres at 50 ms uncached blows the budget on the first hit. DynamoDB is ~5–10 ms and per-partition write ceiling is 1k WCU — at 500K req/s aggregate we'd need careful partition design and we'd still pay more than Redis. Redis sorted set + Lua is the canonical primitive (see `technologies/redis.md` "rate limiting — sliding-window with sorted sets + Lua").
- **Why per-pod local cache + token bucket?** Without it, a 500K req/s fleet generates 500K Redis ops/s. With a 100 ms sync window and 30 services running ~700 pods, we collapse that into ~7K Redis ops/s on the central path. The local bucket is what makes the latency NFR achievable; the central counter is what makes accuracy achievable.

Known weak spots flagged for deep dive: sliding-window correctness with the local-bucket optimization, fail-open behavior under Redis outage, and hot-key behavior for a noisy API key.

---

## 5. Data Model

### 5.1 Quota (Postgres, control plane)

```sql
CREATE TABLE quotas (
  id              BIGSERIAL PRIMARY KEY,
  api_key         TEXT NOT NULL,
  route           TEXT,                        -- NULL = key-level default
  limit_count     INT  NOT NULL,
  window_seconds  INT  NOT NULL,
  action          TEXT NOT NULL DEFAULT 'throttle',
  version         BIGINT NOT NULL,             -- bumped on every change
  updated_at      TIMESTAMPTZ NOT NULL DEFAULT now(),
  UNIQUE (api_key, route)
);
```

Tiny table (≤ a few hundred thousand rows). Postgres is the right call: ACID, easy to inspect, change-data-capture is straightforward.

### 5.2 Counter (Redis, data plane)

For each Subject `S`:

```
KEY  rl:{hash16(S)}:S           # Redis hash-tag {…} pins the key to one shard
TYPE Sorted Set
MEMBER  request_id              # unique per request
SCORE   epoch_ms                # request timestamp
TTL     window_seconds + 60s    # auto-cleanup if subject goes idle
```

The hash tag `{hash16(S)}` is critical: it lets us pre-shard with consistent hashing while still keeping all operations on one Subject co-located on a single Redis node — the Lua script needs that, and it's the cheapest way to guarantee atomicity. We don't use `S` directly in the tag because some api_keys are long; a 16-char hash is enough cardinality (~65K buckets) for even spread across 16 shards.

### 5.3 Local quota cache (per pod)

In-process map keyed by `(api_key, route?)` → `Quota`. Refreshed via the broadcast topic. Bounded to 100K entries with LRU eviction; the working set per pod is much smaller in practice.

---

## 6. Deep Dives

### 6.1 Sliding window — getting it right (and cheap)

The naive sliding-window-log approach (sorted set + `ZCARD`) is *exact* but stores one entry per request. At 500K req/s with W=60s, that's 30M entries cluster-wide — fine for RAM but the per-key set on a noisy API key gets large.

**Pick: sliding-window-counter (a.k.a. weighted-window).** Two fixed-window counters, weight the previous window proportionally to how far we are into the current one:

```
count = curr_window_count + prev_window_count * (1 - elapsed_in_curr_window / W)
```

Lua script (runs atomically on the shard owning the subject):

```lua
-- KEYS[1] = rl:{tag}:S
-- ARGV: now_ms, window_ms, limit, cost
local key       = KEYS[1]
local now       = tonumber(ARGV[1])
local W         = tonumber(ARGV[2])
local limit     = tonumber(ARGV[3])
local cost      = tonumber(ARGV[4])

local curr_idx  = math.floor(now / W)
local elapsed   = now % W
local prev_idx  = curr_idx - 1

local curr_field = "c:" .. curr_idx
local prev_field = "c:" .. prev_idx

local curr = tonumber(redis.call("HGET", key, curr_field) or "0")
local prev = tonumber(redis.call("HGET", key, prev_field) or "0")

local weighted = curr + math.floor(prev * (1 - elapsed / W))

if weighted + cost > limit then
  return {0, limit - weighted, W - elapsed}    -- {allowed, remaining, retry_after_ms}
end

redis.call("HINCRBY", key, curr_field, cost)
redis.call("PEXPIRE", key, W * 2)
return {1, limit - weighted - cost, 0}
```

Trade-offs:
- **Memory:** O(2) fields per Subject vs. O(N) entries — orders of magnitude less.
- **Accuracy:** ±~1% in the worst case (Cloudflare's own analysis of this algorithm), well within our ±5% NFR.
- **Atomicity:** Lua runs single-threaded on one shard, so the RMW is race-free.

We considered **token bucket on the central store** (`SET tokens, last_refill` + Lua refill). It's slightly cheaper on memory but conflates "rate" with "burstiness" in a way that's harder to explain to API consumers ("1000/min" should mean what they think it means). Sliding-window-counter maps directly to the spec.

### 6.2 Latency — staying under 5 ms p99

Round-trip math:
- gRPC same-AZ to RL service: ~0.5 ms.
- RL service to Redis (same AZ): ~0.5 ms.
- Lua script: <0.2 ms.
- Total when we go to the central path: ~2 ms p50, ~4 ms p99 with healthy network.

That's already inside budget — but only when nothing degrades. To get a comfortable margin and protect against tail latency, **the SDK keeps a local token bucket per Subject**:

- On a successful Check, RL returns `(remaining, sync_after_ms)`. SDK seeds a local bucket with `min(remaining, fleet_pod_share)` tokens valid for `sync_after_ms`.
- `fleet_pod_share` is computed as `remaining / known_pod_count_for_subject`. We over-estimate the pod count slightly so we're conservative (we'd rather under-allow locally than over-allow globally).
- On every request: SDK decrements the local bucket. If tokens > 0, **return without any network call**. p99 is then dominated by in-process map lookup, ~10 µs.
- When the bucket empties or `sync_after_ms` elapses, SDK calls `Check` again. The accumulated cost since last sync is what gets charged centrally.

Effect on p99: the **vast majority** of decisions never leave the pod. The 5 ms budget is consumed only on sync calls, which are bounded to ~10/sec/Subject/pod. The "long tail" of slow Redis calls (tail-amplification under load) becomes a non-issue for end-user-visible latency.

Trade-off: a brief over-allow during a quota cut. If we drop a key's limit from 10K/min to 100/min, every pod with cached tokens may serve up to one bucket's worth above the new limit before it next syncs. We bound this by capping `sync_after_ms` at 1 second — the worst over-allow window is small.

Why not call Redis from the SDK directly and skip the RL service? Two reasons: (1) we'd be shipping the Lua script, the Redis client config, and the cluster topology to ~30 services in 5+ languages — operationally painful; (2) the RL service is a chokepoint where we can implement *global* fail-open, observability, and quota-version reconciliation once. The RL service adds one hop but it's same-AZ gRPC; it's worth it.

### 6.3 Fail-open under store outage

The hardest NFR. The rule: **a Redis cluster outage must never increase end-user error rate.** Sequence:

1. **SDK-level circuit breaker.** If Check timeouts exceed 1% over a 5-second window, the SDK opens a breaker against the RL service and falls back to its **local token bucket only**. Local buckets keep refilling on a "best effort" schedule (using the last known quota and a coarse rate calculation). This means we keep enforcing a *reasonable* limit per pod without central coordination.
2. **RL service-level breaker.** Each RL pod tracks Redis errors per shard. If a shard's error rate crosses a threshold, the pod *fail-opens* responses for subjects on that shard: returns `allowed=true, remaining=limit, retry_after_ms=0` and increments a `rl_failopen_total` counter. The breaker auto-closes after a 30-second probe window of success.
3. **Per-shard isolation.** Because subjects are sharded, a single Redis node failure only affects subjects on that shard. The other 15 shards keep enforcing normally.
4. **Replica failover.** Redis Cluster has 1 primary + 2 replicas per shard. We use `WAIT 1 50` (wait for at least one replica to ack, with 50 ms timeout) for non-critical writes; for the rate-limit Lua, we accept primary-only writes — losing a few seconds of counter state on failover is acceptable per the accuracy NFR.

The trade-off is named explicitly: under a full Redis outage, every subject is briefly unlimited (modulo the per-pod local bucket, which is meaningful — at ~700 pods each enforcing its `fleet_pod_share`, the aggregate is roughly the original limit). We *deliberately* prefer this over a hard outage. We instrument it so the on-call sees `rl_failopen_total` spike immediately.

What does the SDK do if it can't reach the RL service *and* its local bucket is empty? It allows the request and emits a warning metric. "Fail-open" is the contract.

### 6.4 Scaling to 500K req/s — the sharding plan

Key numbers driving the plan:
- 500K req/s aggregate.
- ~700 pods across the fleet (gateway + 30 services).
- Local-bucket hit rate target: ≥ 99% of decisions resolved in-process.
- Therefore central path: ~5K req/s, well below a single Redis shard's ~100K ops/s ceiling — even one shard would be enough.

So why 16 shards? Headroom and isolation:

- **Headroom for hot keys.** A noisy API key (50K req/s) on its own can saturate the *local bucket sync* path for any pod hosting it. With 16 shards, we have room to pin hot subjects to dedicated shards if we ever observe a problem. (Hot-key salting — `hash(api_key + minute)` — is *not* appropriate here because we'd shard one subject's counter across many keys, defeating the atomic Lua. The right move is dedicated shards via the directory layer if needed.)
- **Isolation.** A single shard outage takes down 1/16 of subjects, not all of them. Combined with §6.3, this means partial outages stay partial.
- **"Start with 64 shards"?** That's the canonical advice for primary stores. For a Redis Cluster sized to RAM rather than ops, 16 is enough — total counter footprint is small (KBs per active subject, single-digit GB cluster-wide) and Redis re-sharding (`CLUSTER RESHARD`) is online. We can grow to 32/64 if we ever pin lots of dedicated subjects.

Shard key: hash of `(api_key, route)`. High cardinality (millions of subjects), even distribution (random hash), and aligned with our dominant query (Check is always per-subject). Consistent hashing under the hood means adding a shard moves only 1/N subjects' counters — and counters are ephemeral anyway (TTL = 2W), so the "loss" is at most a few minutes of imprecision on moved subjects.

### 6.5 Quota propagation — config consistency

Quotas are read 500K times/sec and written maybe 10 times/day. Pure read-heavy. The pattern:

- Postgres is the source of truth.
- A change-feed (Postgres logical replication or Debezium) publishes onto a Kafka **compacted topic** keyed by `(api_key, route)`. Compaction means a pod that subscribes fresh gets the latest quota for every subject without replaying history.
- Each SDK and RL pod is a Kafka consumer; on update, atomically swap the local quota cache entry. The `quota_version` on each Decision lets the caller log "this decision was made under v42" for debugging.
- If Kafka is down, pods keep serving the last quota they saw. This is fine — quotas don't need real-time consistency to enforce *something*.

We considered a simpler pull model (RL service polls Postgres, SDK polls RL service every N seconds). Rejected: 700 pods × poll-every-5s = 140 req/s wasted, and propagation latency is bounded by 2 × poll interval. Push via compacted topic gives sub-second propagation and zero idle traffic.

Why not Redis Pub/Sub for quota fan-out? At-most-once. A pod that briefly disconnects misses a quota update silently. Kafka's durable + compacted semantics are worth the operational footprint here, *and* most orgs at this scale already have Kafka.

---

## 7. Trade-offs called out

| Choice | Trade-off |
|---|---|
| Sliding-window-counter (not log) | ±1% accuracy in exchange for O(2) memory per subject. |
| SDK local token bucket | Brief over-allow on quota cuts; in exchange, p99 stays under 5 ms in the common case. |
| Fail-open | Under full Redis outage, limits effectively disappear (modulo local buckets). We accept this rather than take down the gateway. |
| AP, eventually consistent quotas | Quota changes propagate in ~1s, not instantly. Acceptable for the use case. |
| Central RL service + SDK (vs. pure sidecar) | One extra hop; in exchange, polyglot SDK is thin and Lua/cluster topology lives in one place. |
| Redis (vs. DynamoDB) | We run Redis Cluster ourselves. In exchange, ~1ms hot-path latency and atomic Lua. |
| 16 shards (vs. 64) | Less headroom for dedicated hot-key shards; matches our footprint, easy to grow online. |

---

## 8. What we'd build first (MVP) vs. iterate on

**MVP (week 1–4):**
- RL service with gRPC `Check`, Lua sliding-window-counter, 4-shard Redis Cluster.
- SDK in the two languages used by the gateway and the most-trafficked services.
- Postgres-backed Quota store + simple admin API. Polled refresh (5s) instead of Kafka — good enough at MVP scale.

**Iterate (week 4+):**
- Local token bucket + circuit breaker in the SDK (the latency optimization).
- Kafka compacted topic for quota propagation.
- Per-shard fail-open and observability dashboards.
- Grow to 16 shards.
- Pin hot subjects (only if we see the problem).

This sequencing keeps the cardinal sin off the table — at every checkpoint we have a complete, working limiter that satisfies a useful subset of the NFRs, and we layer on optimization where the data shows we need it.

---

## 9. Observability checklist

(So we know when any of the above assumptions break.)

- `rl_check_latency_seconds` histogram (SDK, RL service, Redis) — alert on p99 > 5 ms.
- `rl_local_bucket_hit_ratio` — alert if < 95% (means the local fast path stopped working).
- `rl_failopen_total` — alert on any non-zero rate (means a shard is unhealthy).
- `rl_quota_version_skew` — max version seen vs. cluster median; alert on > 5 versions behind.
- `rl_429_total` per `(api_key, route)` — for the API team and the customer.
- `redis_lua_errors_total` — alert on any.
