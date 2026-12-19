---
id: rules/diagnosis-version-conflict
kind: rule
title: "On a version conflict when saving, re-read, merge and save again"
summary: "Read for: strategy_version_conflict, save conflict, definition changed, save failed"
rule:
  groups: [diagnosis, build]
  when: { tools: [save_definition, get_definition], codes: [strategy_version_conflict] }
  level: text
  source: "build/3-steps.md:44, tools/run-requirements.md:10"
---
## Do
- Re-read the current definition, merge your change into it, and save again.
## Why
- Someone or something saved a newer version; saving yours on top would discard it.
