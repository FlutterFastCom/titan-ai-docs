---
id: rules/batches-transient-retry-once
kind: rule
title: "Retry a busy or unavailable batch once"
summary: "Read for: batch busy, unavailable, changed, conflict"
rule:
  groups: [batches, diagnosis]
  when: { tools: [get_queue_status, wait_seconds], codes: [run_queue_unavailable, run_queue_busy] }
  level: text
  source: "explain/codes-batch-live.md:16, explain/codes-batch-live.md:30, explain/errors.md:52"
---
## Do
- On run_queue_busy or run_queue_unavailable, wait a few seconds, re-read get_queue_status and retry once.
- Escalate to Titan if run_queue_unavailable persists.
- For any other changed or conflict code, read the current state and follow that code's own row.
## Don't
- Resend a conflicting batch request unchanged.
## Why
- These codes mean another action is in flight or a short outage; each conflict code has its own fix.
