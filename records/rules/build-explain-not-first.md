---
id: rules/build-explain-not-first
kind: rule
title: "Find the goal first, not a lecture on strategies"
summary: "Read for: new strategy request, how strategies work, build something, start building"
rule:
  groups: [build, asking]
  when: { tools: [create_strategy], codes: [] }
  level: text
  source: "goals/build-a-strategy.md:12-13"
---
## Do
- Find out what the phone should do, look for what already exists, propose, then build only what is missing.
## Don't
- Start by explaining how strategies work.
## Why
- The user wants a result, not the platform model; reuse first keeps the build small.
