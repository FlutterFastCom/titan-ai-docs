---
id: rules/diagnosis-fixed-definition
kind: rule
title: "Call a run fixed only when a later run passed the failure point"
summary: "Read for: is it fixed, report a fix, fixed now, proved fix"
rule:
  groups: [diagnosis]
  level: text
  source: "goals/fix-a-failed-run.md:65-66"
---
## Do
- Call a run fixed only when you changed its cause and a later run of the same strategy on that phone got past where it failed.
## Why
- A change that was never run against the real failure is a hope, not a fix.
