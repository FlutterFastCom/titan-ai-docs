---
id: rules/batches-requeue-failed-item
kind: rule
title: "Requeue a failed batch item after checking it did not post"
summary: "Read for: failed item, requeue, retry item, completed batch"
rule:
  groups: [batches, posting]
  when: { tools: [requeue_queue_item, resume_queue, list_queue_items], codes: [] }
  level: text
  source: "assistant/protocol-core.md:50, goals/run-at-scale.md:31-36, now/what-to-do-now.md:29"
---
## Do
- Check that a failed posting item did not already post, then requeue it with requeue_queue_item without asking.
- When the batch had completed it becomes waiting; resume it with resume_queue without asking.
## Why
- A failed item can still have posted, and a requeue would then post twice.
