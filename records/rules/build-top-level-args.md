---
id: rules/build-top-level-args
kind: rule
title: "Send only path, query, body and idempotencyKey"
summary: "Read for: tool arguments, top-level fields, wait_seconds args, read_titan_guide args"
rule:
  groups: [build]
  when: { tools: [wait_seconds, read_titan_guide], codes: [] }
  level: refuse
  source: "build/2-ai-steps.md:66, build/index.md:28, tools/requests-and-retries.md:10"
---
## Do
- Send only path, query, body and idempotencyKey at the top level of a Titan API tool call, with body a JSON object.
- Call wait_seconds with only seconds (1-30) and read_titan_guide with only page.
## Don't
- Add any other top-level field.
## Why
- The server refuses any other top-level field and sends nothing.
