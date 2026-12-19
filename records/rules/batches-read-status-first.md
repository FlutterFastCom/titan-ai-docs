---
id: rules/batches-read-status-first
kind: rule
title: "Read the batch status before acting"
summary: "Read for: what next, batch state, after a code"
rule:
  groups: [batches]
  when: { tools: [get_queue_status], codes: [] }
  level: text
  source: "explain/codes-batch-live.md:11"
---
## Do
- Read get_queue_status before deciding what to do next with a batch.
## Why
- The batch may have moved on since you last looked.
