---
id: rules/batches-account-not-default
kind: rule
title: "Set accounts per item, never as a batch default"
summary: "Read for: batch default, account default, exclusive default"
rule:
  groups: [batches, accounts]
  when: { tools: [set_queue_draft_default, update_queue_draft_item_overrides], codes: [run_queue_draft_exclusive_default_forbidden] }
  level: refuse
  source: "tools/queues.md:14, explain/codes-batch-drafts.md:22"
---
## Do
- Set an account per item with update_queue_draft_item_overrides or through the per-item choice.
## Don't
- Set an account as a default for the whole batch.
## Why
- Only one run may use an account at a time, so Titan refuses it as a batch-wide default.
