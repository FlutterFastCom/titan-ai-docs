---
id: rules/batches-clone-fallback
kind: rule
title: "Fall back to a new draft when a batch cannot be copied"
summary: "Read for: copy batch, clone failed, not cloneable"
rule:
  groups: [batches]
  when: { tools: [clone_queue_as_draft, create_empty_queue_draft, list_queues], codes: [run_queue_clone_source_changed, run_queue_clone_source_not_cloneable, run_queue_clone_unsupported] }
  level: text
  source: "explain/codes-batch-drafts.md:35, explain/codes-batch-drafts.md:36, explain/codes-batch-drafts.md:37"
---
## Do
- If the source changed, re-read it and clone again with a fresh operation id.
- If it is not cloneable or cloning is unsupported, check its state with list_queues and build a new draft with create_empty_queue_draft.
## Why
- Draft, ready and stopped batches cannot be copied, so a fresh draft is the only way forward.
