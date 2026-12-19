---
id: rules/build-step-keys
kind: rule
title: "Omit keys on new steps; never invent them"
summary: "Read for: step key, new step, reparent step, definition keys"
rule:
  groups: [build]
  when: { tools: [save_definition], codes: [] }
  level: text
  source: "build/3-steps.md:23, tools/recovery.md:25"
---
## Do
- Omit key on every new or reparented step.
- Keep a returned key only when the step stays under the same parent.
## Don't
- Invent step keys or UUIDs.
## Why
- The server allocates keys; an invented or moved key is refused.
