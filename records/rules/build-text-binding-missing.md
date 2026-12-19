---
id: rules/build-text-binding-missing
kind: rule
title: "Saved prompt not attached: check the step and run settings"
summary: "Read for: text binding missing, saved prompt, text writing failed"
rule:
  groups: [build]
  level: text
  source: "explain/codes-run-text-media.md:18"
---
## Do
- In your own strategy, check that the step and the run settings pick the saved prompt, then run again.
## Why
- The step's saved prompt was not attached to this run.
