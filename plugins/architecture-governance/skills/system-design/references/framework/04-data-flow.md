---
title: "Stage 4: Data Flow (optional)"
parent: "[The Delivery Framework](README.md)"
time_budget: ~5 minutes
---

# Data Flow (~5 min) — *only when applicable*

## TL;DR

For backend / data-processing systems (web crawler, ETL pipeline, analytics, ad aggregation), describe the high-level sequence of steps the data goes through. Skip for ordinary request/response product systems.

## When to include

- Pipeline-shaped systems with a long sequence of actions
- Streaming/aggregation systems
- Anything where the request cycle isn't the right framing

## What good output looks like

A simple numbered list. Example for a [web crawler](../examples/web-crawler.md):

1. Fetch seed URLs
2. Parse HTML
3. Extract URLs
4. Store data
5. Repeat

## When to skip

Standard CRUD product systems. Including a data-flow section here is noise.

## See also

- [Next: High-Level Design](05-high-level-design.md)
- [Worked example: Web Crawler](../examples/web-crawler.md)
- [Worked example: Ad Click Aggregator](../examples/ad-click-aggregator.md)
- [Long-running tasks pattern](../patterns/long-running-tasks.md)
