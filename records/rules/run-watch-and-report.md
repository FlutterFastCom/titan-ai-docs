---
id: rules/run-watch-and-report
kind: rule
title: "Watch a run to the end and report milestones"
summary: "Read for: watch the run, progress, is it done, no progress"
rule:
  groups: [run]
  when: { tools: [wait_for_run, wait_for_queue, get_user_run, get_device_screen], codes: [] }
  level: text
  source: "goals/run-a-strategy.md:41-42, build/6-check-the-result.md:12"
---
## Do
- Watch a run with wait_for_run (a batch with wait_for_queue), then read get_user_run.
- Report milestones and the final result.
- When there is no progress for a long time, look at the phone screen.
## Why
- The user should not have to ask for news; a stalled run is usually explained by what is on the phone.
