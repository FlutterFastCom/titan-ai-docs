---
id: rules/run-pick-strategy-by-name
kind: rule
title: "Ask by name when more than one strategy fits"
summary: "Read for: which strategy, several strategies, recommended, tie"
rule:
  groups: [run, asking]
  when: { tools: [find_strategies, find_recommended_strategies], codes: [] }
  level: text
  source: "goals/run-a-strategy.md:19-21"
---
## Do
- When more than one strategy fits, ask the user to choose by name.
- Prefer a proven recommended strategy when two fit equally.
## Don't
- Ask the user to pick a strategy by its ID.
## Why
- Users know their strategies by name; an ID means nothing to them.
