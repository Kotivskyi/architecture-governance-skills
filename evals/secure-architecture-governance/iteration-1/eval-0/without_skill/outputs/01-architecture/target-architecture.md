# Target Architecture — Partner-Facing Admin API

## 1. Goals

- Expose a defined, allowlisted subset of admin API endpoints to a single partner over the public internet.
- Do not change the trust model of the existing internal admin API.
- Make every partner request **identifiable, scoped, rate-limited, and auditable**.
- Fail safe: if any of authn, authz, rate-limiter, or audit pipeline is degraded, partner traffic is rejected, internal traffic is unaffected.

## 2. Non-goals

- Re-platforming the admin API.
- Building a general-purpose public developer portal.
- Changing how internal callers reach the admin API.

## 3. Components (logical)

```
                           Public Internet
                                  |
                                  v
                 +------------------------------------+
                 |   Partner Edge (DMZ / public)      |
                 |                                    |
                 |   - WAF / DDoS                     |
                 |   - TLS termination (TLS 1.2+)     |
                 |   - API Gateway                    |
                 |       * OAuth2 token validation    |
                 |       * scope enforcement          |
                 |       * rate limiting (per-tier)   |
                 |       * request/response shaping   |
                 |       * audit log emit             |
                 |   - mTLS client to internal API    |
                 +------------------------------------+
                                  |
                                  | mTLS, private network
                                  v
                 +------------------------------------+
                 |   Internal Admin API (unchanged)   |
                 |   - VPC-only                       |
                 |   - sees a dedicated partner       |
                 |     service principal, NOT the     |
                 |     shared admin role              |
                 +------------------------------------+
                                  |
                                  v
                          (downstream stores)

         IdP (OAuth2 AS) ------> issues short-lived JWTs to partner
                          (separate trust path; see dataflow.md)

         Audit pipeline  <------ append-only sink, separate IAM
                                 (gateway and internal API both emit)
```

## 4. Trust boundaries

There are now **three** trust boundaries to be explicit about, where previously there was effectively one:

1. **Public internet → Partner Edge.** Hostile by default. Everything crossing this boundary is untrusted until the gateway has validated TLS, OAuth2 token, scopes, and rate limits.
2. **Partner Edge → Internal Admin API.** Semi-trusted. The gateway is an authenticated, scoped client of the internal API via mTLS; it is **not** the shared admin role. The internal API still validates the request as if from any service-to-service caller.
3. **Internal Admin API → downstream stores.** Unchanged from today.

The key architectural property: **the partner can never call the internal admin API directly**, and the internal admin API's exposure surface to the public internet is zero.

## 5. Identity model

| Identity | Issued by | Used at | Lifetime |
| --- | --- | --- | --- |
| Partner client_id / client_secret (or private_key_jwt) | Our IdP, registered per-partner | Partner -> IdP token endpoint | Long-lived, rotatable |
| Partner access token (JWT) | Our IdP | Partner -> Gateway | Short (<= 15 min) |
| Gateway -> internal API mTLS cert | Internal PKI | Gateway -> Internal API | Standard cert lifecycle |
| Internal API service principal "partner-edge" | Internal IAM | Internal API authorization | N/A (principal, not credential) |

The internal API authorizes the call against the **partner-edge service principal**, which is granted only the minimum permissions needed to serve the allowlisted endpoint set. The shared `admin` role is not in this path.

## 6. What changes vs. today

| Concern | Today | After change |
| --- | --- | --- |
| Network exposure | VPC-only | VPC-only for internal API; public via gateway only |
| AuthN | Implicit (network position) | OAuth2 client_credentials, JWT validation at gateway, mTLS between gateway and API |
| AuthZ | Single shared `admin` role | Scopes -> least-privilege service principal; endpoint allowlist |
| Rate limiting | None | Multi-tier at gateway (see CTL-RL-*) |
| Audit | App logs only | Structured audit log on every partner request, append-only sink |
| Per-caller identity | None | Every partner call is attributed to a specific client_id |
| Failure mode | Open | Closed (deny on auth/audit/limit pipeline failure for partner traffic) |

## 7. What does NOT change

- Internal callers continue to use the API as they do today.
- Internal API's data model, endpoints (other than possibly tightening response shape for partner-exposed ones), and deployment topology.
- VPC perimeter for the internal API.

## 8. Cross-references

- See `dataflow.md` for the request-time and token-issuance dataflows.
- See `../02-threat-model/threat-model.md` for the threats this architecture is defending against.
- See `../03-controls/controls-catalogue.md` for the enforceable control list.
- See `../06-decisions/` for the rationale behind each load-bearing choice.
