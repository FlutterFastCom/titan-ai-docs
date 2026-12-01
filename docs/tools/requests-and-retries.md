---
id: tools/requests-and-retries
audience: both
intents: [keyed request, retry, idempotency key, refusal, rate limited, polling]
tools: [wait_seconds]
---
# Keyed requests, refusals and retries

For a keyed bulk call, mint a fresh canonical lowercase hyphenated UUID for each logical request. Reuse the same key with the identical body only after an uncertain result. Draft collection writes lack that keyed receipt: read current state before retrying. Read `error.code`, safe `error.issues` if present, and `error.message`; do not repeat a rejected call unchanged. Respect owner masking and the schema's `path`, `query`, `body`, and root `idempotencyKey` groups. When a tool returns mcp_rate_limited, call wait_seconds in chunks of at most 30 seconds until retryAfterSeconds has elapsed before retrying. Use wait_seconds between repeated live-state polls; a wait never reserves quota or proves state changed.
