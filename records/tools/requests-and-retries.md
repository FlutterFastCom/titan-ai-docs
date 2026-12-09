---
id: tools/requests-and-retries
kind: reference
title: "Keyed requests, refusals and retries"
summary: "Read for: keyed request, retry, idempotency key, refusal, rate limited, polling"
tools: ["wait_seconds"]
---
# Keyed requests, refusals and retries

For a keyed bulk call, mint a fresh canonical lowercase hyphenated UUID for each logical request. Reuse the same key with the identical body only after an uncertain result. Draft collection writes lack that keyed receipt: read current state before retrying. Keyed draft operations such as create_empty_queue_draft use a path operation_id and offer a receipt lookup; they differ from collection writes without receipts and from operations that take a root idempotencyKey. Read `error.code`, safe `error.issues` if present, and `error.message`; do not repeat a rejected call unchanged. Respect owner masking and the schema's `path`, `query`, `body`, and root `idempotencyKey` groups; the native read_titan_guide takes an optional page and the native wait_seconds takes seconds, and neither uses those REST argument groups. When a tool returns mcp_rate_limited, call wait_seconds in chunks of at most 30 seconds until retryAfterSeconds has elapsed before retrying. mcp_wait_rate_limited has a separate wait-call budget: let its error.retryAfterSeconds elapse before another wait request. mcp_wait_busy is a separate refusal when the active wait slots are full: it supplies no retryAfterSeconds, retry the wait later, and a refused wait does not count toward the delay you were asked to observe. A server shutdown can interrupt a wait and return HTTP 503 mcp_wait_interrupted with no waited time: count only the time that actually elapsed before deciding whether to repeat the original request. Use wait_seconds between repeated live-state polls; a wait never reserves quota or proves state changed.
