---
id: rules/run-wait-not-restart
kind: rule
title: "Wait for a settling run or batch, never restart it"
summary: "Read for: still running, settling, watch a run, watch a batch"
rule:
  groups: [run, batches]
  when: { tools: [wait_for_run, wait_for_queue], codes: [] }
  level: text
  source: "assistant/protocol-core.md:10, assistant/protocol-core.md:149"
---
## Do
- When a run or batch is still settling, call wait_for_run or wait_for_queue, then read its state again.
- Watch runs and batches with those two tools.
## Don't
- Start the run or batch again while it is still settling.
- Watch it with your own polling loop.
## Why
- A second start doubles the work on the phone (and can post twice); the wait tools return as soon as the state changes.
