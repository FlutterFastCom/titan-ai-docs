---
id: rules/diagnosis-bulk-conflict
kind: rule
title: "On bulk_conflict, fix the clashing row and send again"
summary: "Read for: bulk_conflict, 409 import, duplicate row, stale row"
rule:
  groups: [diagnosis]
  when: { tools: [write_resources, list_resources], codes: [bulk_conflict] }
  level: refuse
  source: "build/1-content.md:41, explain/errors.md:57"
---
## Do
- Know that nothing was written on bulk_conflict.
- Read the current rows, remove or fix the duplicate or stale row, then send the batch again.
## Why
- The server rejects the whole batch when one row clashes, so resending it unchanged fails every time.
