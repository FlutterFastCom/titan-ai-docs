---
id: rules/run-tap-offscreen
kind: rule
title: "Rerun, then fix the step, on an off-screen tap"
summary: "Read for: tap offscreen, tap outside screen, tap missed"
rule:
  groups: [run, build]
  level: text
  source: "explain/codes-run-tools.md:30"
---
## Do
- Run again.
- If it repeats, fix the step's instructions.
## Why
- A single off-screen tap is often a one-off; a repeat means the step describes the wrong place.
