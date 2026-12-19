---
id: rules/build-prove-alone
kind: rule
title: "Say it works only after a run finished alone"
summary: "Read for: test run, prove it works, helped step, set up start state"
rule:
  groups: [build, run]
  level: text
  source: "goals/build-a-strategy.md:62-69"
---
## Do
- Explore the app, then set the phone to the start state the strategy expects.
- Once the run plays, let nothing but the strategy touch the phone.
- Fix and run again until one run finishes alone; only then say it works.
## Don't
- Count a step you or a person helped as passed, even if the result appeared.
## Why
- A half-manual strategy is broken; only an unhelped run proves it.
