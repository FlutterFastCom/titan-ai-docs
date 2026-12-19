---
id: rules/batches-refusal-once-then-stop
kind: rule
title: "After a batch refusal, correct once, then stop"
summary: "Read for: batch refused, retry batch, invalid request"
rule:
  groups: [batches, diagnosis]
  when: { tools: [preview_queue, create_and_start_queue, create_queue_draft], codes: [] }
  level: text
  source: "goals/run-at-scale.md:102-103"
---
## Do
- After a batch refusal, read explain/errors, fix only what differs from the documented shapes, and send once more.
- Refused again: stop and tell the user plainly.
## Don't
- Keep guessing further variants of the request.
## Why
- Guessed variants rarely land and each one burns time and rate limit.
