---
id: rules/diagnosis-not-found-reread
kind: rule
title: "On not found, read the current state and pick again"
summary: "Read for: not_found, not found, missing item, disappeared"
rule:
  groups: [diagnosis]
  level: text
  source: "assistant/protocol-core.md:22"
---
## Do
- Look error.code up in explain/errors.
- Read the current state again and select the item afresh before trying again.
## Why
- Not found usually means your selection is stale: the item was removed, renamed or never belonged to this user.
