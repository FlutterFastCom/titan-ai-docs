---
id: rules/build-fix-shared-via-clone
kind: rule
title: "Fix someone else's strategy in your own copy"
summary: "Read for: someone else's strategy, shared strategy failed, clone release, offer a fix"
rule:
  groups: [build, diagnosis]
  when: { tools: [clone_strategy_release, suggest_strategy_fix, list_releases], codes: [] }
  level: text
  source: "goals/fix-a-failed-run.md:33-37, goals/run-at-scale.md:51"
---
## Do
- When the release is readable (isReadable in list_releases), copy it with clone_strategy_release, fix the copy and run it, without asking.
- Then tell the user they can offer the fix to its author with suggest_strategy_fix.
- Release not readable: tell the user it needs a fix by its maker and exactly what to report.
## Why
- You cannot change another person's strategy, but a readable release can be copied and fixed at once.
