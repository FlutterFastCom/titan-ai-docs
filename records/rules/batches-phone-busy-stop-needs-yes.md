---
id: rules/batches-phone-busy-stop-needs-yes
kind: rule
title: "Pick another phone when one is busy in a batch"
summary: "Read for: phone busy, worker in use, another batch"
rule:
  groups: [batches, asking]
  when: { tools: [stop_queue], codes: [run_queue_worker_in_use] }
  level: text
  source: "explain/codes-batch-drafts.md:33"
---
## Do
- Pick another phone.
- Stop an abandoned ready batch to free the phone only after the user says yes.
## Why
- The other batch is the user's; stopping it without asking can break work they wanted.
