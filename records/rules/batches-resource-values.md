---
id: rules/batches-resource-values
kind: rule
title: "Send accounts and posts as resource values"
summary: "Read for: accounts in batch, posts, resource kind, rowId"
rule:
  groups: [batches, accounts]
  when: { tools: [get_release_run_inputs, get_release_input_options, preview_queue, create_and_start_queue], codes: [] }
  level: text
  source: "goals/run-at-scale.md:70-74, recipes/many-accounts.md:12, tools/queues.md:14, tools/run-requirements.md:12"
---
## Do
- Send accounts, posts, descriptions and Wi-Fi as kind resource, with typeId and schemaVersion from get_release_run_inputs.
- Take the rowId from get_release_input_options.
## Don't
- Send them as kind entity.
- Send an option's label as the value.
## Why
- The batch refuses a value that does not match the release's input shape.
