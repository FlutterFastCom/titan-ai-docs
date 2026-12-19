---
id: rules/batches-one-driver
kind: rule
title: "A batch has exactly one driver input"
summary: "Read for: driver, canBeDriver, selector, no eligible driver"
rule:
  groups: [batches]
  when: { tools: [get_release_run_inputs, preview_queue, create_and_start_queue, create_queue_draft, create_run, play_run], codes: [run_queue_invalid_request, run_queue_draft_invalid_request] }
  level: refuse
  source: "tools/recovery.md:15, goals/run-at-scale.md:49-51, goals/run-at-scale.md:53-57, goals/run-at-scale.md:112-113, explain/codes-batch-live.md:18, explain/codes-batch-drafts.md:17"
---
## Do
- Use exactly one whole-strategy input marked canBeDriver (direct) or canBeDraftDriver (draft) as the driver.
- Copy only its queueArgument.selector, and list every other whole-strategy input as fixed or cycle.
- With no eligible driver, run with create_run then play_run.
## Don't
- Use a label as a selector, judge eligibility from the path, or decode a selector.
- Invent a dummy driver list.
## Why
- The driver decides one run per item; Titan refuses any other shape.
