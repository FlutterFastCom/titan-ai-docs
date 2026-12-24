---
id: rules/batches-move-to-fix
kind: rule
title: "Move a running batch onto the fixed release"
summary: "Read for: fixed release, batch running, move batch, new release"
rule:
  groups: [batches, build]
  when: { tools: [move_queue_to_release, requeue_queue_item, requeue_queue_items], codes: [] }
  level: text
  source: "goals/run-at-scale.md:47-51"
---
## Do
- After fixing and releasing while a batch runs, make run settings from the new release and move the batch with move_queue_to_release without asking.
- Requeue the failed items so they run on the fix.
## Why
- The rest of the batch would keep running the broken steps otherwise.
