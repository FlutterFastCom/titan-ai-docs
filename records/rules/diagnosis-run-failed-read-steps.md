---
id: rules/diagnosis-run-failed-read-steps
kind: rule
title: "On a failed run, read the run and its steps first"
summary: "Read for: run failed, why did it fail, which step failed, failureClass"
rule:
  groups: [diagnosis, run]
  when: { tools: [get_user_run, list_user_run_steps, list_user_runs], codes: [run_failed, retry_budget_exhausted, phone_return_timeout] }
  level: text
  source: "assistant/protocol-core.md:46, goals/fix-a-failed-run.md:11, build/6-check-the-result.md:18, explain/errors.md:44"
---
## Do
- Read get_user_run and list_user_run_steps: which step failed, on which attempt, and its failureClass.
- Then follow goals/fix-a-failed-run.
## Why
- The run record says where and how it failed; without it any fix is a guess.
