# Architecture Documentation Decision: None Required

**Change under review:** Add utility function
`formatOrderDate(date: Date, locale: string): string` to the company utils
package. Implementation delegates to the platform-built-in
`Intl.DateTimeFormat`. No other code changes.

## Decision

**No architecture documentation (ADR, arc42 update, design note, or RFC) is
required.** Standard code review plus unit tests are sufficient.

## Reasoning

Architecture documentation exists to preserve decision context that a future
reader could not reconstruct from the code itself, or that affects parties
beyond the change author. None of the usual triggers apply here:

| Trigger for architectural documentation                              | Present? |
| -------------------------------------------------------------------- | -------- |
| Introduces a new external dependency or library                      | No — `Intl` is a JavaScript built-in (ECMA-402), already available in every supported runtime. |
| Crosses a module / service / bounded-context boundary                | No — pure function, single utils package. |
| Changes a public contract consumers rely on (breaking or semantic)   | No — net-new symbol, additive only. |
| Affects data flow, persistence, or state                             | No — pure, stateless, no I/O. |
| Has security, privacy, compliance, or PII implications               | No — formats a `Date`; no secrets, auth, or user data handling. |
| Has non-trivial performance, scaling, or availability impact         | No — O(1) wrapper around a native API. |
| Picks one option among several with meaningful long-term trade-offs  | No — `Intl.DateTimeFormat` is the standard, idiomatic choice for locale-aware date formatting on every modern JS runtime. There is no realistic alternative worth recording (date-fns / Day.js / Moment would be heavier and add a dependency; rolling our own is strictly worse). |
| Establishes a pattern others must follow                             | No — it is itself an application of an existing pattern (small, focused utility in the utils package). |
| Reverses or deviates from an existing decision                       | No. |

What a reader six months from now needs in order to understand this code is
already fully captured by:

- The function signature `formatOrderDate(date: Date, locale: string): string`.
- A short JSDoc / TSDoc block on the function (locale semantics, what happens
  on invalid input, the fixed format options if any).
- Unit tests pinning the expected output for representative locales.

Producing an ADR or arc42 section for this would be ceremony without
decision-support value: it would restate the obvious, dilute the signal of
genuinely architectural records, and impose a maintenance cost on every
future reader who has to skim past it.

## What the author should do instead

1. Add a TSDoc comment on `formatOrderDate` covering:
   - Accepted `locale` format (BCP 47 tag) and fallback behavior.
   - The `Intl.DateTimeFormat` options used (e.g. `dateStyle`), so callers
     know what shape of string they get.
   - Behavior on `Invalid Date` input (throw vs. return empty — pick one and
     state it).
2. Add unit tests covering: a known locale (e.g. `en-US`), a non-Latin locale
   (e.g. `ja-JP`), and the invalid-input case.
3. Ship via normal code review. No ADR. No arc42 change. No design doc.

## When this decision would change

Re-open the question and write an ADR if any of the following is later added
to the same change:

- Replacing `Intl.DateTimeFormat` with a third-party date library
  (date-fns, Luxon, Day.js, Moment, etc.).
- Introducing a project-wide date/time formatting policy or a wrapper layer
  that all teams must route through.
- Server-side rendering concerns (e.g. ICU data availability in a stripped
  Node runtime, Cloudflare Workers, etc.) that force a non-obvious choice.
- Timezone handling beyond what `Intl.DateTimeFormat` does by default.
