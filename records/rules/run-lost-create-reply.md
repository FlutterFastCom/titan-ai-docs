---
id: rules/run-lost-create-reply
kind: rule
title: "Recover a lost create_run reply without making a second run"
summary: "Read for: lost reply, timeout on create, duplicate run, operationId"
rule:
  groups: [run, diagnosis]
  when: { tools: [create_run, list_user_runs], codes: [run_create_operation_conflict] }
  level: refuse
  source: "goals/run-a-strategy.md:34-35, build/5-run-it.md:26, build/5-run-it.md:49"
---
## Do
- If the create_run reply is lost, read the run list first to see whether the run exists.
- Resend only with the same operationId and an identical body, within 24 hours.
## Don't
- Resend a changed body under the same operationId; Titan refuses it with run_create_operation_conflict.
## Why
- A blind resend can create a second run on the same phone and account.
