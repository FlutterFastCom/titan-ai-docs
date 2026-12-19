---
id: rules/run-read-state-not-repeat
kind: rule
title: "Read the run state instead of repeating the call"
summary: "Read for: already running, not playable, play refused"
rule:
  groups: [run, diagnosis]
  when: { tools: [play_run, get_user_run], codes: [run_already_running, run_not_playable] }
  level: refuse
  source: "build/5-run-it.md:50"
---
## Do
- On run_already_running or run_not_playable, read the run's real state with get_user_run.
## Don't
- Repeat the same play call.
## Why
- The run is already going or has ended; repeating the call is refused the same way.
