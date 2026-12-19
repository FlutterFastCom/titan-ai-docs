---
id: rules/build-tool-contract-unavailable
kind: rule
title: "Tool contract unavailable: retry once, then re-release"
summary: "Read for: tool contract unavailable, phone action not prepared, release lacks tool"
rule:
  groups: [build, diagnosis]
  level: text
  source: "explain/device-and-app-codes.md:44"
---
## Do
- Retry the run once.
- If the strategy is the user's own, re-save and re-release it with the tool included.
- If it is a shared strategy, fix your copy of its release (goals/fix-a-failed-run step 3).
- Still failing after that: Titan support.
## Why
- The strategy's saved tool contract or release lacks a tool the step uses, or one phone action could not be prepared.
