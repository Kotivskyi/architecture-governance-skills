# Security Architecture Decision Record (S-ADR)

> **Producer:** `secure-architecture-governance` skill
> (template: `adr-template.md`).
>
> **Why this is an S-ADR (not a general ADR):** the decision is
> primarily about **non-repudiation** (`S-03`) and **integrity** of
> the audit pipeline against threats `T-3` and `T-5`. The general
> reliability of the audit pipeline (graceful degradation, no loss)
> is documented in `ADR-0003`; this S-ADR focuses on the integrity /
> non-repudiation framing and the security controls.

## ID and Title

- ID: **S-ADR-003**
- Title: Audit pipeline integrity and non-repudiation
- Status: **accepted**
- Date: 2026-05-06
- Author(s): Security + Partner API team

## Context

Per-partner audit is the **system of record** for what each partner
did. Partners may dispute actions in the future (commercial,
regulatory, or incident-response context). The audit must therefore
be:

- **Complete** — no silent loss (general reliability concern,
  `ADR-0003` covers the mechanism).
- **Tamper-evident** at the schema and consumer layers.
- **Replay-safe** — re-driving the spool or re-consuming the topic
  must not duplicate or lose audit rows.

This S-ADR records the **security controls** layered on top of the
reliability mechanism.

## Decision

We will:

1. Sign / hash audit envelopes at the producer (Partner API service)
   with a deterministic envelope schema; the consumer rejects
   envelopes whose hash does not match.
2. Make the audit consumer **idempotent** on
   `(partner_id, action_id)` — replays of the spool or topic produce
   the same audit row.
3. Store the canonical audit stream in the **`partner.audit`** Kafka
   topic with **log-compaction off** (append-only) and long
   retention; `partner.actions` is the producer-side hot stream and
   may have shorter retention.
4. Restrict write access to the audit table and `partner.audit` topic
   to the audit consumer's principal only — no other workload may
   write.

## Security and Architecture Implications

- **Trust boundaries:** Reinforces `TB-4` (Pod → Kafka) and `TB-5`
  (Audit consumer → Audit Store) with envelope-level integrity
  controls.
- **Defense in depth:** TLS+SASL on Kafka (transport), envelope
  hash (data layer), idempotent sink (replay safety), restricted
  write principals (authorisation), append-only retention
  (immutability) — five independent controls.
- **Least privilege:** Only the audit consumer principal can write
  to `partner.audit` and the Audit Store. Partner API service is
  scoped to producing on `partner.actions` only.
- **Fail-safe defaults:** Envelope hash mismatch = consumer drops
  the message into a DLQ for human review (does not silently
  ingest tampered data).
- **Attack surface reduction:** No partner-facing write path to
  audit. Reads are scoped (`GET /v1/audit/me`).
- **Separation of concerns:** Audit envelope creation is in a
  dedicated component (`AuditEnvelopeWriter`); the spool drainer
  is a sidecar; the consumer is its own deployment. Each has
  one clear responsibility.
- **Secure configuration / secret handling:** Hash key (HMAC) for
  envelope integrity lives in the secret store; rotated quarterly.
- **Supply-chain implications:** Kafka client + crypto library
  pinned; CVEs tracked.

## Alternatives Considered

| Option | Security trade-offs | Reason for rejection |
|--------|---------------------|----------------------|
| Plain envelopes, trust transport | Minimal overhead | No tamper detection at the data layer; conflates transport security with data integrity |
| Per-event signature with asymmetric key per pod | Strongest non-repudiation across pods | Operational complexity high for v1; HMAC with rotated key sufficient for partner-vs-platform dispute resolution; reconsider at compliance escalation |
| Compacted `partner.audit` topic | Smaller storage | **Rejected**: log compaction allows tombstones, breaks append-only invariant |
| Single shared topic, no `partner.audit` projection | Simpler topology | Mixes hot producer-side stream with canonical record; harder to enforce different retention and ACLs |

## Compliance Evidence

| Standard / framework | Applies? | Reference / control IDs | Evidence location |
|----------------------|----------|-------------------------|-------------------|
| `NIST SSDF` (SP 800-218) | Y | PS.3 (preserve software integrity), RV.2 (assess vulns) | Envelope hash test + replay test |
| `CWE Top 25` | Y | CWE-117 (Log Injection), CWE-345 (Insufficient Verification of Data Authenticity) | `threat-model.md` T-3, T-5 |
| `OWASP ASVS` (Level 1/2/3) | Y — **Level 2** | V7.1, V7.2 (Logging and Monitoring), V8.3 (Sensitive data) | `arc42-section-8-security.md` §8.7 |
| `SBOM` / `VEX` / `SLSA` | Y | Crypto / Kafka client in SBOM | CI artefact store |
| `OWASP SAMM` | Y | Operations / Incident Management; Verification / Security Testing | future SAMM assessment |
| `Zero Trust` (NIST SP 800-207) | Y | Tenets 5 (asset integrity monitoring), 7 (information collection) | `zero-trust-applicability.md` |
| `EU CRA` (Reg. 2024/2847) | Y | Logging and integrity of records | `arc42-section-8-security.md` §8.7 |
| ISO 27001/27002 (A.8.27 / A.8.28) | Y | Secure architecture; A.8.15 (Logging) | This S-ADR + arc42 §8.7 |
| Other (name) | — | — | — |

## Consequences

- **Positive:**
  - Tamper-evident audit pipeline; partner disputes resolvable
    against the canonical `partner.audit` stream.
  - Replay safety lets us aggressively replay the spool on recovery
    without operational fear.
  - Mitigates `T-3` and `T-5`.
- **Negative / accepted trade-offs:**
  - HMAC key rotation needs a runbook.
  - DLQ for tampered envelopes is a new operational surface
    requiring on-call tooling.
- **Required follow-up work:**
  - DLQ runbook + alert.
  - Quarterly HMAC key rotation drill.
  - Audit-replay drill (annual).
- **Re-evaluation trigger:**
  - Any incident touching `T-3` or `T-5`
  - Compliance escalation (e.g. customer demands cryptographic
    non-repudiation with asymmetric signatures)
  - Default cadence: 12 months

## Cross-References

- Related ADRs / S-ADRs: `../../architecture/adr/0003-on-disk-audit-spool-with-bounded-write-refusal.md`
  (general reliability framing of the same pipeline)
- Threat model entries: `T-3`, `T-5`
- arc42 Section 8 sections affected: §8.7 Logging and Monitoring,
  §8.8 Secrets (HMAC key), §8.10 Deployment Security
