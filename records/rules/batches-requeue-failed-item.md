---
id: rules/batches-requeue-failed-item
kind: rule
title: "Requeue a failed batch item after checking it did not post"
summary: "Read for: failed item, requeue, retry item, completed batch"
rule:
  groups: [batches, posting]
  when: { tools: [requeue_queue_item, requeue_queue_items, resume_queue, list_queue_items], codes: [] }
  level: text
  source: "assistant/protocol-core.md:50, goals/run-at-scale.md:35-46, now/what-to-do-now.md:29"
---
## Do
- Check that a failed posting item did not already post, then requeue it with requeue_queue_item without asking. Several at once (requeue_queue_items): check each one first, and leave out any you cannot tell.
- When the batch had completed it becomes waiting; resume it with resume_queue without asking.
## Why
- A failed item can still have posted, and a requeue would then post twice.
