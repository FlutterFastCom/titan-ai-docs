---
id: rules/run-start-without-asking
kind: rule
title: "Start the run without asking and say so"
summary: "Read for: start the run, go ahead, should I start"
rule:
  groups: [run]
  when: { tools: [create_run, play_run], codes: [] }
  level: text
  source: "goals/run-a-strategy.md:32-34"
---
## Do
- Start the run without asking once everything is set, and say that you started it.
- When the run posts, start it only after the private test passed.
## Why
- The user asked for the result; a "shall I start?" question only delays it.
