---
id: rules/asking-path-not-allowed-manager
kind: rule
title: "Repeated path_not_allowed goes to the manager"
summary: "Read for: agent refuses the request, path not allowed, repeated refusal, escalate"
rule:
  groups: [asking]
  level: text
  source: "cases/phone-readiness-more.md:125"
---
## Do
- When path_not_allowed repeats, ask the user's manager.
## Why
- The PC Agent is refusing what was asked; repeating it will not change the answer.
