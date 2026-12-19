---
id: rules/diagnosis-conflict-reread
kind: rule
title: "On a conflict, read the current state before retrying"
summary: "Read for: conflict, 409, changed meanwhile, request key reuse"
rule:
  groups: [diagnosis]
  level: text
  source: "assistant/protocol-core.md:26"
---
## Do
- Read the current state before retrying.
- Reuse a request key only with the identical body, and only after an uncertain result.
## Don't
- Repeat a rejected call unchanged.
## Why
- A conflict means something changed since you last read; resending the same call either fails again or overwrites the newer change.
