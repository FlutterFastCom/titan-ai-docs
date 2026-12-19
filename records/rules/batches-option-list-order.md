---
id: rules/batches-option-list-order
kind: rule
title: "List draft options only after the per-item choice is set"
summary: "Read for: driver not set, options cannot be listed, selector not found, driver options"
rule:
  groups: [batches]
  when: { tools: [edit_queue_draft, update_queue_draft_item_overrides, list_queue_draft_driver_options, get_queue_draft], codes: [run_queue_draft_driver_not_set, run_queue_draft_driver_entity_unsupported, run_queue_draft_argument_entity_unsupported, run_queue_draft_argument_selector_is_driver, run_queue_draft_argument_selector_not_found] }
  level: text
  source: "explain/codes-batch-drafts.md:23, explain/codes-batch-drafts.md:24, explain/codes-batch-drafts.md:25, explain/codes-batch-drafts.md:26, explain/codes-batch-drafts.md:27"
---
## Do
- Set the per-item choice with edit_queue_draft before listing options.
- When options cannot be listed, set the values directly through item overrides or the run settings.
- Use list_queue_draft_driver_options for the driver setting, and only settings get_queue_draft lists.
## Why
- Option lists depend on the driver, and some kinds of record cannot be listed at all.
