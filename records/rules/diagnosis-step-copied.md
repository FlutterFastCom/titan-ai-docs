---
id: rules/diagnosis-step-copied
kind: rule
title: "On strategy_step_copied, call the strategy instead of copying it"
summary: "Read for: strategy_step_copied, copied steps, reuse another strategy, call step"
rule:
  groups: [diagnosis, build]
  when: { tools: [save_definition], codes: [strategy_step_copied] }
  level: refuse
  source: "build/3-steps.md:46"
---
## Do
- Replace the copied step with a call step pinned to that strategy and version.
- If you can read but not call that strategy, write the step your own way.
## Why
- The server refuses steps copied from another strategy; reuse goes through a pinned call so the author's work stays theirs.
