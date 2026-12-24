---
id: rules/batches-pin-preset-version
kind: rule
title: "Pin the run settings version in preview and start"
summary: "Read for: strategyPresetVersionId, expectedItemCount, preview, start batch"
rule:
  groups: [batches]
  when: { tools: [preview_queue, create_and_start_queue], codes: [] }
  level: text
  source: "goals/run-at-scale.md:18-19, goals/run-at-scale.md:92"
---
## Do
- Pass the run settings' current version id as strategyPresetVersionId to both preview_queue and create_and_start_queue.
- Send the preview's itemCount as expectedItemCount on start.
## Why
- Without the pin the start can run different settings or a different item count than the preview showed.
