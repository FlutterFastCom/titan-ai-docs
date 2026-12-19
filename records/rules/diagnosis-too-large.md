---
id: rules/diagnosis-too-large
kind: rule
title: "When a request body is too large, send a smaller one"
summary: "Read for: too_large, body too large, payload too large, request rejected size"
rule:
  groups: [diagnosis]
  when: { tools: [save_definition, write_resources], codes: [too_large, mcp_body_too_large, payload_too_large] }
  level: refuse
  source: "assistant/protocol-core.md:30, explain/errors.md:28, explain/errors.md:59, build/3-steps.md:48"
---
## Do
- Send a smaller body: split the batch or shorten the content, then send again.
## Why
- The server rejects the whole request over its size limit; the same body will always be refused.
