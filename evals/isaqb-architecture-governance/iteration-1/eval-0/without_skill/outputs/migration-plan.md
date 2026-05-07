# Migration Plan — Monolith to Orders + Fulfillment

This is the *architectural* migration plan. Detailed task tracking lives in the
team's planning tool; this doc captures the cutover shape and the non-obvious
risks.

## Strategy: Strangler, with Fulfillment carved off first

The monolith stays as the system of record for orders. We stand up Fulfillment
as a new service that *reads* from the monolith via Kafka, then move warehouse
integration into Fulfillment, then finally split the monolith codebase into the
Orders service.

We deliberately do **not** big-bang split the database.

## Phases

### Phase 0 — Preconditions (must complete before Phase 1)

- [ ] Kafka cluster sized and provisioned for `orders.events.v1` (Platform).
- [ ] Schema registry available, schemas published.
- [ ] DLQ topic provisioned with alerting.
- [ ] Product sign-off on the customer-visible semantics change ("placed" no
      longer implies "reserved"; see consistency doc §6).
- [ ] On-call rotations defined for both services (can be the same team for v1).

### Phase 1 — Outbox and event publication from the monolith

- Add an `outbox` table and the relay process inside the existing monolith.
- Publish `OrderPlaced` and `OrderCancelled` for **every** order placed.
- No consumer yet — we just verify the producer side is healthy.
- Verification: outbox-lag dashboard, message volume matches order volume,
  zero schema-validation failures over 7 days.

### Phase 2 — Fulfillment service in shadow mode

- Build the Fulfillment service. It consumes the topic and writes its own DB,
  but **does not yet talk to the warehouse**. The monolith continues to do that.
- Run a reconciliation job comparing Fulfillment's projection to the monolith's
  fulfillment tables. Discrepancies are bugs, not architecture issues.
- Exit criterion: 7 consecutive days of zero reconciliation discrepancies.

### Phase 3 — Hand warehouse integration to Fulfillment

- Feature-flag the cutover per region or per warehouse.
- For flagged traffic: monolith stops calling the warehouse; Fulfillment starts.
- Roll forward in stages: 1% → 10% → 50% → 100%.
- Keep the monolith's warehouse code in place but unused until 100% for one week,
  in case we need to roll back.
- Exit criterion: 100% traffic on Fulfillment for 7 days, error budget intact.

### Phase 4 — Split the monolith

- Now that warehouse logic is gone, the monolith *is* the Orders service in all
  but name.
- Rename, extract into its own repo / deployable, drop the now-unused fulfillment
  tables (after a backup window).
- DB stays where it is — no data migration in this phase. (If we later want a
  separate Orders DB cluster, that's a follow-up, not part of the split.)

### Phase 5 — Cleanup

- Remove dead code, dead migrations, dead config.
- Confirm all docs in this directory still match reality; update or close out
  ADRs if anything changed during the migration.

## Rollback

Each phase has its own rollback:

- **Phase 1:** disable the relay, stop publishing. Monolith is unaffected.
- **Phase 2:** turn off the consumer. Topic retention buffers events; we replay
  on resume.
- **Phase 3:** flip the feature flag back. Monolith resumes warehouse calls.
  This is the riskiest rollback because both sides have written reservations
  in the warehouse during the transition — keep the cutover window short and
  monitor reservation duplication.
- **Phase 4:** keeping the old monolith repo as a tag/branch for at least 90 days.

## Non-goals during migration

- No new features in either service during the split. Bug fixes only.
- No DB schema changes beyond what the migration itself requires.
- No customer-visible UX changes beyond the "placed vs reserved" wording.

## Risks specific to migration (vs. steady-state risks in the consistency doc)

| Risk | Mitigation |
|---|---|
| Outbox publishes events the consumer doesn't yet understand | Phase 1 ships the schema; Phase 2 is allowed to lag, but the schema is frozen before Phase 1 goes live. |
| Reconciliation job has bugs that hide real inconsistencies | Run it against a known-good window first; require manual review of the first week of output. |
| Phase-3 dual-writes to the warehouse | Use idempotency keys on warehouse calls so a duplicated reservation is a no-op rather than a double-hold. |
| Team fatigue, half-finished split | Time-box each phase; if a phase exceeds 2x its budget, stop and re-plan rather than push through. |
