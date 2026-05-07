# Dataflows

Two dataflows matter for security review: token issuance, and a partner request at runtime.

## 1. Token issuance (OAuth2 client_credentials)

```
Partner backend                Our IdP (OAuth2 AS)
       |                              |
       | (1) POST /oauth2/token       |
       |     grant_type=client_creds  |
       |     client_id=...            |
       |     client_secret=... OR     |
       |     client_assertion=JWT     |
       |     scope="reports.read ..." |
       |----------------------------->|
       |                              | (2) Validate client creds
       |                              |     Validate requested scopes
       |                              |     are registered to client
       |                              |
       |    (3) 200 OK                |
       |    { access_token, exp,      |
       |      scope, token_type }     |
       |<-----------------------------|
       |
   (cache token until ~80% of TTL,
    then refresh by repeating step 1)
```

Key properties:

- TLS 1.2+ on the IdP token endpoint, no exceptions.
- Tokens are **short-lived** (<= 15 minutes). No refresh tokens for client_credentials.
- Scopes are **registered per-client at the IdP**. Partner cannot ask for a scope they were not granted; the IdP issues only the intersection.
- Prefer `private_key_jwt` (signed JWT client assertion) over a shared client_secret if the partner can support it. See ADR-002.

## 2. Partner request at runtime

```
Partner backend         Edge (Gateway)             Internal API           Audit sink
       |                     |                         |                       |
       | (1) HTTPS request   |                         |                       |
       |  Authorization:     |                         |                       |
       |   Bearer <JWT>      |                         |                       |
       |-------------------->|                         |                       |
       |                     | (2) Verify TLS, parse   |                       |
       |                     |     JWT, check sig vs.  |                       |
       |                     |     IdP JWKS, exp, aud, |                       |
       |                     |     iss                 |                       |
       |                     |                         |                       |
       |                     | (3) Check scope covers  |                       |
       |                     |     requested endpoint  |                       |
       |                     |                         |                       |
       |                     | (4) Apply rate limits   |                       |
       |                     |     per client, per     |                       |
       |                     |     endpoint, global    |                       |
       |                     |                         |                       |
       |                     | (5) Re-issue request    |                       |
       |                     |     over mTLS as the    |                       |
       |                     |     "partner-edge"      |                       |
       |                     |     service principal,  |                       |
       |                     |     forward client_id   |                       |
       |                     |     and request_id in   |                       |
       |                     |     signed headers      |                       |
       |                     |------------------------>|                       |
       |                     |                         | (6) Authorize against |
       |                     |                         |     partner-edge SP,  |
       |                     |                         |     check endpoint is |
       |                     |                         |     in allowlist      |
       |                     |                         |                       |
       |                     |                         | (7) Execute, return   |
       |                     |                         |     response          |
       |                     |<------------------------|                       |
       |                     |                         |                       |
       |                     | (8) Emit audit event:   |                       |
       |                     |  client_id, scope,      |                       |
       |                     |  endpoint, status,      |                       |
       |                     |  request_id, latency,   |                       |
       |                     |  bytes_in/out, src_ip   |                       |
       |                     |---------------------------------------------> |
       |                     |                         |                       |
       |                     |                         | (8b) Internal API     |
       |                     |                         |   also emits its      |
       |                     |                         |   own audit row,      |
       |                     |                         |   correlated by       |
       |                     |                         |   request_id          |
       |                     |                         |---------------------->|
       |                     |                         |                       |
       | (9) HTTPS response  |                         |                       |
       |<--------------------|                         |                       |
```

### Failure-mode behavior

| Failure | Behavior |
| --- | --- |
| TLS handshake fails | Connection rejected at the edge, no audit event needed (no identity). |
| JWT invalid / expired / wrong audience | 401, audit event recorded with `auth_result=invalid_token`. |
| Scope does not cover endpoint | 403, audit event with `auth_result=insufficient_scope`. |
| Rate limit exceeded | 429 with `Retry-After`, audit event with `result=rate_limited`. |
| Audit pipeline unavailable | Partner traffic rejected (fail-closed, see CTL-AUD-04). Internal traffic unaffected. |
| Internal API unavailable | 502/503 to partner, audit event with `result=upstream_error`. Circuit breaker engages. |
| Endpoint not in partner allowlist | 404 (not 403 — do not confirm existence). Audit event with `result=not_in_allowlist`. |

### Correlation

- A `request_id` (UUID) is generated at the gateway on every inbound request.
- It is forwarded to the internal API as a signed header, included in audit events from both sides, and returned to the partner in a response header so they can quote it in support tickets.

## 3. Token revocation / kill-switch dataflow

```
Security operator -> IdP admin: revoke client_id (or rotate keys)
                  -> Gateway:    push deny-list entry (immediate, do not wait for token TTL)
                  -> Internal API: optional, defense-in-depth deny on partner-edge SP if fully cutting off
```

The gateway-level deny-list exists because access tokens are bearer tokens with a TTL; revocation at the IdP only stops *new* tokens being issued. The deny-list provides a same-second cut-off for in-flight tokens. See CTL-OPS-03.
