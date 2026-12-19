---
id: rules/build-call-never-copy
kind: rule
title: "Reuse by calling the released version, never copy steps"
summary: "Read for: reuse a strategy, copy steps, strategy not reusable, call step"
rule:
  groups: [build]
  when: { tools: [save_definition], codes: [strategy_not_reusable, strategy_step_copied] }
  level: refuse
  source: "goals/build-a-strategy.md:71-73"
---
## Do
- Reuse a strategy through a call step to its exact released version.
- On strategy_not_reusable, build that part once as your own and call it from then on.
## Don't
- Copy another strategy's steps or prompts into yours.
## Why
- A copy drifts when the original is fixed; the server refuses copied steps.
