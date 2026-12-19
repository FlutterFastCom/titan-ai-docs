---
id: rules/build-plan-before-build
kind: rule
title: "Send the plan in one message before building"
summary: "Read for: strategy plan, before building, open questions, reuse first"
rule:
  groups: [build]
  when: { tools: [create_strategy], codes: [] }
  level: text
  source: "goals/build-a-strategy.md:22-24"
---
## Do
- Before building, send one message with: main job, done when, start state, inputs, parts (reused or new with the searches that found nothing), open questions.
- Build only when open questions is empty.
- Reuse first; put the new, unique part last.
## Why
- A written plan catches wrong assumptions before steps are built on them.
