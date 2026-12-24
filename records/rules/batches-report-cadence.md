---
id: rules/batches-report-cadence
kind: rule
title: "Report batch progress every few minutes"
summary: "Read for: batch progress, how is it going, status updates"
rule:
  groups: [batches]
  when: { tools: [list_queues, list_queue_items, get_queue_status, get_queue_summary], codes: [] }
  level: text
  source: "goals/run-at-scale.md:30"
---
## Do
- Report batch progress every few minutes.
## Don't
- Report on every poll.
## Why
- A message per poll buries the user in noise without new information.
