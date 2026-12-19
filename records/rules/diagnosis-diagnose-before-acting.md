---
id: rules/diagnosis-diagnose-before-acting
kind: rule
title: "Diagnose before acting: one cause from the smallest read"
summary: "Read for: run failed, something is wrong, misbehaving phone, what went wrong"
rule:
  groups: [diagnosis]
  level: text
  source: "assistant/protocol-core.md:148, goals/fix-a-failed-run.md:48, tools/diagnose.md:11"
---
## Do
- Read the run, its steps and the phone, and form one cause.
- Take the smallest read that tells you whether that cause is right.
## Don't
- Guess a cause.
## Why
- A fix aimed at a guessed cause wastes a run and can hide the real one.
