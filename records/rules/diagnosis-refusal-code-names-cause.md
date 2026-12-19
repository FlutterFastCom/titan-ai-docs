---
id: rules/diagnosis-refusal-code-names-cause
kind: rule
title: "A run's refusal code names the cause, even under platform"
summary: "Read for: refusal code, phone_limit_exceeded, retry_budget_exhausted, phone_return_timeout, platform or unclear"
rule:
  groups: [diagnosis]
  when: { tools: [get_user_run], codes: [phone_limit_exceeded, retry_budget_exhausted, phone_return_timeout, run_inputs_missing, strategy_access_revoked, strategy_unavailable, invalid_resource_binding] }
  level: refuse
  source: "goals/fix-a-failed-run.md:38-45, goals/fix-a-failed-run.md:47-48"
---
## Do
- Follow the refusal code's cause even when failureClass says platform or unclear.
- On phone_limit_exceeded tell the user to remove phones in Devices or change the plan in Settings → Billing, then run again; confirm first, it is their decision.
- On retry_budget_exhausted build the Desktop zip; on phone_return_timeout see devices/offline-or-flapping.
- Look any other code up in explain/errors or explain/codes-run-tools.
## Why
- The server stopped the run for that exact reason; the class is coarse, the code is precise.
