---
id: rules/batches-fresh-key-per-batch
kind: rule
title: "Use a fresh key for each logical write"
summary: "Read for: idempotencyKey, resourceId, retry write, bulk write"
rule:
  groups: [batches, build]
  when: { tools: [write_resources], codes: [] }
  level: text
  source: "build/1-content.md:31, tools/resource-types.md:10, tools/requests-and-retries.md:10"
---
## Do
- Mint a fresh lowercase hyphenated UUID idempotencyKey for each logical batch or request.
- Pre-allocate each new resourceId as a fresh lowercase UUID once and keep it with the body.
- Reuse the same key only with the identical body after an uncertain result.
## Why
- A reused key with a new body is refused, and a new key on a retry can save the rows twice.
