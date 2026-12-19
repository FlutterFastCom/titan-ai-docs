---
id: rules/batches-reread-on-state-codes
kind: rule
title: "Re-read the batch on a state code"
summary: "Read for: not found, status conflict, item changed, phone not in batch"
rule:
  groups: [batches]
  when: { tools: [list_queues, get_queue_status, list_queue_items, list_queue_workers], codes: [run_queue_not_draft, run_queue_not_found, run_queue_status_conflict, run_queue_item_changed, run_queue_item_not_found, run_queue_item_not_requeueable, run_queue_worker_not_found, run_queue_worker_status_conflict] }
  level: text
  source: "explain/codes-batch-live.md:20, explain/codes-batch-live.md:21, explain/codes-batch-live.md:22, explain/codes-batch-live.md:23, explain/codes-batch-live.md:24, explain/codes-batch-live.md:26"
---
## Do
- Re-read the matching list (list_queues, get_queue_status, list_queue_items or list_queue_workers) and pick the action that fits now.
## Why
- These codes mean your picture of the batch is out of date.
