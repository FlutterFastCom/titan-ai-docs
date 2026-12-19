---
id: rules/batches-reset-needs-yes
kind: rule
title: "Ask before a change that clears batch items"
summary: "Read for: reset required, change strategy, clears items"
rule:
  groups: [batches, asking]
  when: { tools: [edit_queue_draft], codes: [run_queue_draft_reset_required] }
  level: text
  source: "explain/codes-batch-drafts.md:21"
---
## Do
- Ask the user before resending with the reset policy, saying it clears the items already in the batch.
## Don't
- Reset the draft without the user's agreement.
## Why
- The reset throws away the items and phone assignments the user set up.
