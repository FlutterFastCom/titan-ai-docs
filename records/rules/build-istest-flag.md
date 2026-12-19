---
id: rules/build-istest-flag
kind: rule
title: "Mark a strategy made only to test with isTest"
summary: "Read for: test strategy, isTest, experiment strategy, hide from search"
rule:
  groups: [build]
  when: { tools: [create_strategy, update_strategy_metadata], codes: [] }
  level: text
  source: "goals/build-a-strategy.md:79-81"
---
## Do
- Give a strategy made only to test something isTest: true, on create or in the metadata update.
## Why
- A test strategy is hidden from search, never enters the library and cannot be called by others.
