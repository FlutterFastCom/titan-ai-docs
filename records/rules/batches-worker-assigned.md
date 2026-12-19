---
id: rules/batches-worker-assigned
kind: rule
title: "Move a phone's items before removing it"
summary: "Read for: remove phone, phone assigned, worker assigned"
rule:
  groups: [batches]
  when: { tools: [remove_queue_draft_workers], codes: [run_queue_worker_assigned] }
  level: text
  source: "explain/codes-batch-drafts.md:32"
---
## Do
- Move or remove the phone's draft items first, then call remove_queue_draft_workers.
## Why
- A phone with items still assigned cannot leave the draft.
