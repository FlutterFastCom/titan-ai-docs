---
id: rules/batches-device-id-kinds
kind: rule
title: "Use the right phone id in each batch tool"
summary: "Read for: rowId, UDID, workerId, deviceIds"
rule:
  groups: [batches, devices]
  when: { tools: [create_queue_draft, add_queue_draft_workers, list_queue_workers, list_queue_draft_device_options], codes: [] }
  level: text
  source: "tools/queues.md:10"
---
## Do
- Use the phone rowId in workerDeviceRowIds.
- Use UDIDs in add_queue_draft_workers deviceIds.
- After the draft exists, use the queue-scoped option tools with its queueId, and take workerId from list_queue_workers.
## Why
- Each tool expects its own kind of id; the wrong one is refused or picks no phone.
