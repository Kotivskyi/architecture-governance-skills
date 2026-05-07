---
title: Handling Large Blobs
parent: "[Patterns](README.md)"
status: preview-summary
---

# Handling Large Blobs

## TL;DR

Multi-MB to multi-GB files — video, images, documents. Routing them through application servers is "expensive and inefficient." Threshold: anything **>~10 MB** that doesn't need SQL queries belongs in object storage. **Metadata in the DB, bytes in S3, presigned URLs for direct client ↔ storage transfer, CDN with signed URLs for delivery.**

## Shape

- **Metadata** in the core DB (`file_id`, `owner`, `size`, `s3_key`, `status`, `uploaded_at`).
- **Bytes** in S3 / GCS / Azure Blob.
- **Upload** — client gets a **presigned PUT URL**, uploads directly, S3 emits an event, backend marks status.
- **Download** — client gets a **signed GET URL** (often via CDN); access auth happens at URL-issue time.

## Production extras

- **Resumable uploads** — survive flaky mobile networks.
- **Multipart uploads** — parallel transfers for large files.
- **Progress tracking** — visible to the client.
- **Lifecycle policies** — auto-delete or move to cold storage after N days.

## Use when

- Any non-trivial media or file payload.

## Don't use when

- Payloads are small enough that the round-trip overhead of presigned URLs isn't justified.
- **Never** make blob storage your primary database.

## Watch for

- **State drift** between DB metadata and storage. Use storage event notifications (S3 → SQS / Lambda) and periodic reconciliation.
- **Abandoned partial uploads** — multipart uploads cost money until they complete or expire.
- **Abuse / unauthorized uploads** — issue narrowly scoped, short-TTL presigned URLs.
- **Signed-URL expiry tuning** — too short kills slow connections; too long is a security hole.

> "A 100 MB file stored as a BLOB kills query performance, backup times, and replication."

## Pitfalls

- HTML or large blobs in queue messages — see [web crawler](../examples/web-crawler.md).
- Streaming files through the app server — wastes bandwidth and CPU.
- No CDN for downloads — every read is a round-trip to origin.
- DB and storage out of sync after a crash — no reconciliation job.

## See also

- [long-running-tasks](long-running-tasks.md) — for downstream encoding / processing
- [api-gateway](../technologies/api-gateway.md)
- [url-shortener-bitly](../examples/url-shortener-bitly.md) (CDN / 302 strategy is in the same family)
