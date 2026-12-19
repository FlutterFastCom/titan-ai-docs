---
id: rules/build-decide-order
kind: rule
title: "Decide: run it, call parts, improve your own, or design"
summary: "Read for: whole job fits, call parts, improve own strategy, nothing fits"
rule:
  groups: [build]
  when: { tools: [create_strategy], codes: [] }
  level: text
  source: "goals/build-a-strategy.md:48-51"
---
## Do
- A candidate does the whole job: run it instead of building.
- Candidates do parts: build a new strategy that calls them by exact strategyId and strategyVersionId, and build only the missing parts.
- The user's own strategy is close: improve it.
- Nothing fits: design from recipes/index.
## Why
- The fixed order keeps building to the smallest piece that is really missing.
