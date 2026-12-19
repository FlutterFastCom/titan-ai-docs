---
id: rules/batches-cooldown-nothing
kind: rule
title: "Nothing to do on a cooldown conflict"
summary: "Read for: cooldown, skip cooldown, bypass cooldown"
rule:
  groups: [batches]
  when: { tools: [list_queue_workers], codes: [run_queue_worker_cooldown_conflict] }
  level: text
  source: "explain/codes-batch-drafts.md:34"
---
## Do
- Re-read list_queue_workers and carry on; nothing needs fixing.
## Why
- The phone had no cooldown to skip.
