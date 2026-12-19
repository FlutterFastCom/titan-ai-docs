---
id: rules/build-irreversible-no-retry
kind: rule
title: "Mark must-not-repeat steps irreversible, with no retries"
summary: "Read for: irreversible, autoRetries, posting step, reset confirm"
rule:
  groups: [build, posting]
  when: { tools: [save_definition], codes: [] }
  level: refuse
  source: "build/3-steps.md:37, build/3-steps.md:38"
---
## Do
- Mark an action that must not run twice (posting, a reset confirm) irreversible: true.
## Don't
- Set autoRetries on a step marked irreversible.
## Why
- A retried post or reset happens twice; the executor refuses to retry an irreversible step.
