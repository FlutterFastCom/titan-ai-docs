---
id: rules/diagnosis-failure-evidence
kind: rule
title: "Read a failed run's evidence before guessing"
summary: "Read for: failed step, what the phone showed, transcript, lastCommandFailure, failureClass"
rule:
  groups: [diagnosis]
  when: { tools: [list_activity, get_user_message_screenshot, get_device_screen, read_run_transcript, get_user_run], codes: [] }
  level: text
  source: "goals/fix-a-failed-run.md:14-27"
---
## Do
- Read list_activity and get_user_message_screenshot for what the phone showed then; use get_device_screen only for what it shows now.
- Read read_run_transcript for what the AI tried.
- Read the run's failureClass, lastStepFailure and lastCommandFailure before guessing.
## Don't
- Call lastCommandFailure the root cause.
## Why
- lastCommandFailure is only the latest failed phone command; a later action may have recovered from it.
