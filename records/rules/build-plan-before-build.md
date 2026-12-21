---
id: rules/build-plan-before-build
kind: rule
title: "Send the plan in one message before building"
summary: "Read for: strategy plan, before building, open questions, reuse first"
rule:
  groups: [build]
  when: { tools: [create_strategy, check_plan], codes: [strategy_plan_code_required] }
  level: text
  source: "goals/build-a-strategy.md:22-24"
---
## Do
- Before building, run the plan through `check_plan`, then send the user one message with: main job, done when, start state, inputs, parts (reused, or new with when each is done), your questions; end the reply there.
- Create only with the plan code `check_plan` returned for the plan the user agreed to.
- Reuse first; put the new, unique part last.
## Why
- A written plan catches wrong assumptions before steps are built on them.
