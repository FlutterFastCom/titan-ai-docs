---
id: rules/batches-limits-honest
kind: rule
title: "Tell the user what a batch cannot do"
summary: "Read for: pause between runs, stop on failure, batch limits, phone limit"
rule:
  groups: [batches, asking]
  level: text
  source: "goals/run-at-scale.md:108-111"
---
## Do
- Before starting, say that a batch has no pause between runs and no stop after the first failure.
- Say that Titan stops a batch over the phone limit and pauses it when access ends.
- If the user needs pauses or stop-on-failure, offer single runs one after another instead.
## Don't
- Offer a pause between accounts or a stop after a failure as batch options.
## Why
- A batch keeps going until every run is done; promising otherwise misleads the user.
