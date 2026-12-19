---
id: rules/accounts-skip-failed-login
kind: rule
title: "Skip accounts whose last login failed"
summary: "Read for: login failed, pick accounts, bad account"
rule:
  groups: [accounts, run]
  when: { tools: [list_user_runs], codes: [] }
  level: text
  source: "goals/run-a-strategy.md:15, goals/run-at-scale.md:13"
---
## Do
- Read recent runs and skip any account whose last login failed, and warn the user about it.
## Why
- A run on that account would most likely fail the same way.
