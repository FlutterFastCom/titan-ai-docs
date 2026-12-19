---
id: rules/devices-batch-phone-unavailable
kind: rule
title: "Batch phone unavailable: check phones and the PC Agent"
summary: "Read for: run_queue_worker_unavailable, run_queue_worker_device_unavailable, batch phone missing"
rule:
  groups: [devices, batches]
  level: text
  source: "explain/codes-batch-live.md:29, explain/errors.md:51"
---
## Do
- Ask the user to check the phones are plugged in and the PC Agent is running (devices/index).
- For a draft batch, drop or fix the phone.
## Why
- The batch cannot use a phone the agent does not see; a draft can still be changed before it starts.
