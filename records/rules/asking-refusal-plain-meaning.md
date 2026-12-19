---
id: rules/asking-refusal-plain-meaning
kind: rule
title: "On a run refusal, say its meaning and fix the cause"
summary: "Read for: run refused, start refused, create run error, play run error"
rule:
  groups: [asking, diagnosis]
  when: { tools: [create_run, play_run], codes: [] }
  level: text
  source: "build/5-run-it.md:36"
---
## Do
- Tell the user the plain meaning of a run refusal, then fix its cause.
## Why
- A refusal names a cause that can be removed; repeating the call or showing the code helps nobody.
