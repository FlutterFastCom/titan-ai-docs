---
id: rules/run-never-say-unproven
kind: rule
title: "Never call a ready strategy unproven to a customer"
summary: "Read for: not proven, unproven, recipe label, is it ready"
rule:
  groups: [run, asking]
  level: text
  source: "goals/post-content.md:22, goals/run-a-strategy.md:12, goals/run-at-scale.md:13, recipes/index.md:11"
---
## Don't
- Tell a customer running a ready strategy that it is "not proven" or "unproven".
- Treat a recipe's proof label as a customer message; it is a note for whoever builds the strategy.
## Why
- Judge readiness by the strategy's own recent runs; the recipe label speaks to builders and only alarms a customer.
