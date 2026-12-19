---
id: rules/build-check-exact-release
kind: rule
title: "Judge each candidate on its exact release and real steps"
summary: "Read for: check candidate, fit a strategy, read steps, recommended library tie"
rule:
  groups: [build]
  when: { tools: [get_release, get_strategy_run_readiness, get_strategy_overview, find_recommended_strategies], codes: [] }
  level: text
  source: "goals/build-a-strategy.md:36-42, goals/run-a-strategy.md:19-20"
---
## Do
- Check each candidate on the exact releaseId the search returned with get_release, get_strategy_run_readiness and get_strategy_overview.
- Judge fit by what its steps really do, step by step.
- Prefer a candidate also in the recommended library when it fits equally well.
## Don't
- Fit a candidate that needs WDA into a new strategy.
## Why
- Names and numbers mislead; the steps show what a run actually does, and library entries are proven.
