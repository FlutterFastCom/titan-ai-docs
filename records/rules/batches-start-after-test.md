---
id: rules/batches-start-after-test
kind: rule
title: "Start the batch once the test run passed"
summary: "Read for: test passed, start batch, go ahead"
rule:
  groups: [batches]
  when: { tools: [create_and_start_queue], codes: [] }
  level: text
  source: "goals/run-at-scale.md:24-27"
---
## Do
- Once the single test run passed, say so plainly and start the batch without asking, for example "24 runs across 3 phones, starting now".
## Why
- The user already asked for the batch; the test was the only thing it waited for.
