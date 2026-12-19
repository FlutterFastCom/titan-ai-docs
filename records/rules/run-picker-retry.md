---
id: rules/run-picker-retry
kind: rule
title: "Rerun on a picker failure"
summary: "Read for: picker failed, photo picker, picker ids"
rule:
  groups: [run]
  level: text
  source: "explain/codes-run-text-media.md:29, explain/codes-run-text-media.md:30, explain/codes-run-text-media.md:32"
---
## Do
- Run again.
- Escalate to Titan only if it repeats.
## Why
- Picker reads fail now and then; only a repeat points to something Titan must fix.
