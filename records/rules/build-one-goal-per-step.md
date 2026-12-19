---
id: rules/build-one-goal-per-step
kind: rule
title: "One clear goal per step, the end screen as success"
summary: "Read for: step instructions, task prompt, success criteria, step goal"
rule:
  groups: [build]
  when: { tools: [create_prompt_part], codes: [] }
  level: text
  source: "build/2-ai-steps.md:55"
---
## Do
- Give each step one clear goal, with the exact end screen as its success.
## Why
- A single goal with a visible end state is what worked on real phones.
