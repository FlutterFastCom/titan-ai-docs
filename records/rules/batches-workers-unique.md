---
id: rules/batches-workers-unique
kind: rule
title: "List each phone once in a batch"
summary: "Read for: workerDeviceRowIds, phones in batch, assigned phone"
rule:
  groups: [batches, devices]
  when: { tools: [preview_queue, create_and_start_queue], codes: [] }
  level: refuse
  source: "goals/run-at-scale.md:94"
---
## Do
- List each phone once in workerDeviceRowIds.
- Make a pinned assignedWorkerDeviceRowId one of those listed phones.
## Why
- Titan refuses a batch with a repeated phone or an item pinned to a phone not in it.
