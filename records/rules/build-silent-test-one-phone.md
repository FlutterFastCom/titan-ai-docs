---
id: rules/build-silent-test-one-phone
kind: rule
title: "Build silently, test on one phone, report plainly"
summary: "Read for: build flow, first test, report result, scale up"
rule:
  groups: [build]
  level: text
  source: "goals/build-a-strategy.md:91-93"
---
## Do
- Build step by step via build/index silently, with base phone tools first.
- Test on ONE phone; when the test fails, fix it and test again until it passes.
- Report what worked in plain words, then offer the next step.
## Why
- One phone limits damage while the strategy is unproven; the user wants the outcome, not the build steps.
