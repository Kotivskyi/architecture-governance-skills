---
title: "Stage 2: Core Entities"
parent: "[The Delivery Framework](README.md)"
time_budget: ~2 minutes
---

# Core Entities (~2 min)

## TL;DR

List 2–5 well-named nouns that the rest of the design will revolve around. Frame it as a "first draft" — fields are discovered during [HLD](05-high-level-design.md).

## What to do

- Pick the resources implied by the [functional requirements](01-requirements.md). For a Twitter clone: User, Tweet, Follow.
- Use real domain names. Throwaway names like `foo` / `bar` are a missed signal.
- One sentence verbal mapping back to the requirements: "User and Tweet handle 'post a tweet'; Follow handles 'see tweets from people I follow'."

## What good output looks like

A short list and a one-liner connecting it to the requirements. That's it.

## Pitfalls

- Trying to write the full data model now.
- Listing every column.
- Inventing entities the requirements don't justify.

## See also

- [Next: API / System Interface](03-api-design.md)
- [Data modeling](../concepts/data-modeling.md) — how entities turn into a schema later
