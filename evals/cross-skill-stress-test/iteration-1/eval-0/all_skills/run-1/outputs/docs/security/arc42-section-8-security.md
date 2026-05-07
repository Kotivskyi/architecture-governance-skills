# Security Architecture Cross-Cutting Concepts (arc42 Section 8)

> **Producer:** `secure-architecture-governance` skill
> (template: `arc42-security-template.md`).

## Context

- System or release: Partner API v1
- Owner: Partner API team + Security
- Date: 2026-05-06
- Related S-ADRs: `S-ADR-001`, `S-ADR-002`, `S-ADR-003`
- Related threat model entries: see `threat-model.md`

## 8.1 Authentication

- **User authentication mechanism:** **N/A — no end-user identity in
  v1.** Re-evaluate when any v2 endpoint introduces user delegation
  or PII (`AR-002`).
- **Service-to-service authentication:**
  - Partner → Partner API: **OAuth2 client_credentials** with opaque
    bearer tokens; introspection cached 60 s (`S-ADR-001`).
  - Partner API → Internal Admin API: **mTLS** with X.509 client
    cert from workload identity (`S-ADR-002`).
  - Partner API → Kafka: TLS + SASL with topic-scoped principal.
- **Credential storage:**
  - Partner secrets live in the IdP only.
  - mTLS client cert + private key from workload-identity store;
    rotated daily.
  - HMAC key for audit envelope hash in secret store; rotated
    quarterly.
- **Session establishment and revocation:**
  - Tokens are short-lived (≤ 15 min). Revocation is via the IdP;
    cached introspection → up to 60 s revocation lag (accepted in
    `S-ADR-001`).
  - mTLS sessions are HTTP/2 keep-alives; cert rotation closes and
    re-handshakes within rotation window.

## 8.2 Authorisation

- **Access control model:**
  - At the partner edge: **scope-based** (IdP scopes per `client_id`)
    plus **endpoint allowlist** (curated subset enforced at the
    Partner API service).
  - At the internal admin: **RBAC** against the Partner API's
    least-privilege mTLS principal.
- **Policy decision point and policy enforcement point:**
  - PDP: IdP for scope claims; Partner API service for the curated
    allowlist; Internal Admin API for its own RBAC.
  - PEP: `AuthFilter` and route registry in the Partner API service.
- **Privilege boundaries (least privilege application):**
  - Partner API service workload identity has the minimum internal
    admin role needed for the curated subset.
  - Audit consumer principal can write to `partner.audit` and Audit
    Store only; cannot write to `partner.actions`.
- **Administrative-action approval flow:**
  - Adding a new curated endpoint requires (a) PR review by both
    Partner API team and Security, (b) re-run of the threat model
    gate, (c) update to scope claims, (d) update of integration tests.

## 8.3 Encryption in Transit

- **Transport protocols and minimum versions:** TLS 1.3 only on all
  external and internal hops; no fallback. Partner-edge LB exposes
  TLS 1.2 only if measured client compatibility demands it (verified
  not required for v1 partners).
- **Certificate management and rotation:**
  - Partner-edge LB: managed certs from public CA; auto-rotation.
  - mTLS client cert (Partner API → Internal Admin): workload
    identity, daily rotation; TTL > rotation cadence × 2 (`AR-006`).
  - Kafka brokers: managed certs.
- **Inter-service encryption boundaries:** Every service-to-service
  hop in this system uses TLS — no plaintext within the cluster.
- **Mutual TLS where required:** `S-ADR-002` for the internal admin
  hop. Service mesh adoption with SPIFFE is the planned future
  implementation.

## 8.4 Encryption at Rest

- **Storage encryption:**
  - Audit Store (Postgres): managed at-rest encryption (KMS-backed).
  - Kafka topics: managed at-rest encryption (KMS-backed).
  - Redis: at-rest encryption on managed cluster; data is non-PII
    and short-lived but encryption is on by default.
  - On-disk audit spool (PVC): at-rest encryption via the underlying
    block storage (cloud-managed KMS key).
- **Key management (KMS / HSM / Key Vault):** Cloud KMS. Keys
  per-environment.
- **Key rotation cadence:** KMS keys rotated annually; HMAC envelope
  key rotated quarterly.
- **Backup encryption:** Postgres snapshots and PITR encrypted with
  KMS.

## 8.5 Input Validation and Output Encoding

- **Validation strategy at trust boundaries:**
  - At TB-1: schema validation on every request body (allowlist of
    fields per endpoint); content-type + size limits enforced at LB.
  - Token introspection result: strict schema validation before
    insertion into Redis cache (mitigates T-4).
  - Audit envelope: deterministic schema, hashed before publish.
- **Output encoding strategy:** JSON output; **response-field
  allowlist** per endpoint to prevent inadvertent leakage from
  internal admin responses (mitigates T-6).
- **Centralised validation library or pattern:** All edge validation
  flows through a single contract layer; per-endpoint schemas live
  in version-controlled OpenAPI specs.

## 8.6 Error Handling and Resilience

- **Error categorisation:**
  - 4xx for partner-correctable errors (auth, rate limit, bad
    payload, idempotency conflict).
  - 5xx for our-side failures, with `request_id` for support but no
    internal detail.
- **No internal state, stack traces, or connection strings exposed
  externally:** enforced by a response sanitiser in the edge layer.
- **Fail-safe default behaviour:**
  - Auth failure → 401 (deny).
  - Rate-limit exceeded → 429 (deny).
  - Redis unreachable → 503 (deny — `ADR-0002` fail-closed).
  - Audit pipeline saturated → state-changing ops refused
    (`ADR-0003`).
- **Circuit-breaker, retry, timeout policies:**
  - Internal admin API client: 1 s connect, 5 s read, 1 retry on
    idempotent ops, breaker open after 50% errors over 30 s.
  - IdP introspection: 200 ms timeout, no retry on miss (negative
    cache).
  - Kafka producer: bounded retry, no infinite backoff; spool is
    the durability layer.

## 8.7 Logging and Monitoring

- **Log categories:**
  - **Audit** — `partner.actions` → `partner.audit` → Audit Store
    (canonical record of partner activity, signed envelopes).
  - **Security** — auth failures, mTLS handshake failures, rate-
    limit rejections, idempotency conflicts, response sanitiser
    redactions.
  - **Application** — structured logs with `request_id`,
    `partner_id` (where authenticated), no payload bodies.
  - **Access** — LB access logs (long retention, short retention
    on raw form, aggregate metrics longer).
- **Log retention and integrity:**
  - Audit: long retention (≥ 7 years per partner contract); append-
    only `partner.audit` topic + Audit Store; envelope hash check.
  - Security: 1 year hot, 5 years cold.
  - Application: 30 days.
- **Sensitive-data handling in logs:**
  - **No tokens** (full or partial) in logs.
  - **No request payload bodies** in logs.
  - **No PII** (none in v1 by contract).
- **Alerting and incident escalation paths:**
  - mTLS handshake failure rate, token introspection cache miss
    rate, rate-limit 429 rate per partner, spool size, consumer-
    group lag — all alert into the on-call rotation.

## 8.8 Secrets and Configuration

- **Secret store:** Cloud-managed secret store (e.g. AWS Secrets
  Manager / HashiCorp Vault). Workload-identity-issued mTLS certs
  via the workload-identity service.
- **Secret-injection mechanism:** mTLS cert + private key fetched
  at process start (via workload-identity SDK), held only in
  memory; HMAC key fetched on rotation, held in memory.
- **Configuration tiering:**
  - Defaults in code.
  - Per-environment overrides in cluster ConfigMaps.
  - Per-partner config (rate-limit budgets) in a config service
    keyed by `client_id`.
- **No secrets in source or Git-tracked config:** enforced by
  pre-commit hooks + CI scan.

## 8.9 Dependencies and Supply Chain

- **Verified registries used:** Internal artefact registry mirroring
  upstream (Maven Central, npm, Docker Hub) with allowlist.
- **Lock files committed:** Yes, for every language used (`pom.xml`
  / `gradle.lockfile` / `package-lock.json`).
- **Dependency-scanning automation:** Renovatebot for updates;
  Dependency Track for SBOM ingestion; weekly CVE report; Scorecard
  baseline.
- **Build provenance and SBOM artefact location:** SLSA Level 2
  build; SBOM (CycloneDX) and VEX published to artefact registry
  alongside the image.
- **VEX disposition policy for known vulnerabilities:** Open CVEs
  triaged within 7 days; "Affected" CVEs above CVSS 7 block release
  unless an explicit exception is filed in the risks register.

## 8.10 Deployment Security

- **Build platform isolation:** CI runs in an isolated, ephemeral
  build environment; no shared build secrets across projects.
- **Artefact signing and verification:** Container images signed
  (cosign); admission controller verifies signature on cluster
  ingress.
- **Deployment authentication:** Workload identity (OIDC token) for
  deploys; no long-lived API tokens.
- **Runtime hardening:**
  - Read-only root filesystem on Partner API pods (writable PVC for
    audit spool only).
  - Dropped Linux capabilities (default secure profile).
  - NetworkPolicy: egress restricted to IdP, Internal Admin API,
    Redis, Kafka, secret store, workload-identity, observability.
  - SeccompProfile: RuntimeDefault.
- **Rollback and incident-response posture:**
  - Blue/green for Partner API; rollback < 5 min.
  - Internal Admin API can revoke the Partner API mTLS principal at
    workload-identity layer in < 60 s as an emergency kill switch.

## Cross-References

- ASVS verification (with Level): **Level 2** target. Specific
  controls referenced inline; full mapping to be produced as a
  follow-up artefact (not required for v1 acceptance — listed
  alongside `TD-002` planning).
- Zero Trust applicability note: `zero-trust-applicability.md`
  (Partial applicability; tenets 2/3/4/6 implemented, 5/7 partial).
- SAMM assessment entry: not produced for v1; trigger at
  6-month mark (long-lived project review).
