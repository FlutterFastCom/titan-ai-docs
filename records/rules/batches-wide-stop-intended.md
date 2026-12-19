---
id: rules/batches-wide-stop-intended
kind: rule
title: "Cancel one running item through its run"
summary: "Read for: cancel item, running item, stop batch, not cancellable"
rule:
  groups: [batches]
  when: { tools: [cancel_run, stop_queue, hard_pause_queue], codes: [run_queue_item_not_cancellable] }
  level: text
  source: "tools/recovery.md:31, explain/codes-batch-live.md:25"
---
## Do
- Cancel a running item through its linked run with cancel_run.
- When unsure which the user wants, ask whether to stop just that run or the whole batch.
## Don't
- Use stop_queue or hard_pause_queue unless the user wants the whole batch affected.
- Retry or act automatically on this refusal.
## Why
- A running item has no cancel of its own; the queue-wide tools stop every phone in the batch.
