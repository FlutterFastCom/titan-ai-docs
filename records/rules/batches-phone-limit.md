---
id: rules/batches-phone-limit
kind: rule
title: "Explain a batch stopped over the phone limit"
summary: "Read for: phone limit, too many phones, phoneLimitExceeded, plan"
rule:
  groups: [batches, devices]
  when: { tools: [list_queues, create_and_start_queue], codes: [phone_limit_exceeded] }
  level: refuse
  source: "explain/codes-batch-live.md:34, explain/codes-batch-live.md:35, explain/codes-batch-live.md:36, explain/errors.md:39, explain/codes-run-tools.md:57, build/5-run-it.md:45"
---
## Do
- Say the account has more phones than its plan allows.
- Tell the user to remove phones in Devices or change the plan in Settings, Billing.
- Then set up a new batch.
## Don't
- Try to resume or copy the stopped batch.
## Why
- Titan stops such a batch for good; a stopped batch cannot be resumed or copied.
