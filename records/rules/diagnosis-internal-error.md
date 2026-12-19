---
id: rules/diagnosis-internal-error
kind: rule
title: "On internal_error, say it is Titan's side and retry only reads"
summary: "Read for: internal_error, server error, Titan problem, something broke"
rule:
  groups: [diagnosis, asking]
  level: text
  source: "explain/codes-run-tools.md:41"
---
## Do
- Say 'this is a problem on Titan's side, not yours'.
- Re-read the current state, retry only a read, and offer to collect logs.
- Build the zip when it failed a run you could not fix.
## Don't
- Repeat a write that may already have applied.
## Why
- An internal error can happen after the write landed; repeating it risks duplicates while the cause is Titan's.
