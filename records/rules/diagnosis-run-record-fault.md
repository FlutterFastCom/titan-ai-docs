---
id: rules/diagnosis-run-record-fault
kind: rule
title: "Run-record codes are Titan's fault: say so and build the zip"
summary: "Read for: invalid_attempt_evidence, replay_conflict, chat_conflict, invalid_outcome, run record error"
rule:
  groups: [diagnosis, asking]
  when: { tools: [get_user_run, list_user_run_steps], codes: [invalid_attempt_evidence, invalid_leaf, invalid_occurrence, invalid_outcome, invalid_owner, replay_conflict, chat_conflict] }
  level: text
  source: "explain/codes-run-tools.md:44, explain/codes-run-tools.md:45"
---
## Do
- Say plainly that this is on Titan's side and build the Desktop zip (devices/collect-logs).
## Don't
- Retry around it.
## Why
- These codes mean Titan's own run record is inconsistent; no input or retry on the user's side changes that.
