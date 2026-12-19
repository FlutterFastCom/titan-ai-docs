---
id: rules/run-always-play
kind: rule
title: "Always play a run after creating it"
summary: "Read for: create_run, play_run, 202, accepted"
rule:
  groups: [run]
  when: { tools: [create_run, play_run], codes: [] }
  level: text
  source: "build/5-run-it.md:33"
---
## Do
- Always call play_run after create_run.
- Treat an empty or 202 answer as accepted, not as done.
## Why
- create_run only prepares the run; nothing happens on the phone until play_run.
