---
id: rules/build-rerelease-parents
kind: rule
title: "After changing a sub-strategy, re-release its parents"
summary: "Read for: changed sub-strategy, parent strategy, re-release, pins"
rule:
  groups: [build]
  when: { tools: [create_release], codes: [] }
  level: text
  source: "build/7-improve-it.md:16"
---
## Do
- After changing a sub-strategy, release it, then update and re-release every parent that calls it.
## Why
- Parents call an exact version, so they keep running the old one until re-released.
