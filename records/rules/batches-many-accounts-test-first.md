---
id: rules/batches-many-accounts-test-first
kind: rule
title: "Many accounts means a batch after one test run"
summary: "Read for: many accounts, all accounts, batch, test first"
rule:
  groups: [batches, run]
  when: { tools: [create_run, preview_queue, create_and_start_queue], codes: [] }
  level: text
  source: "assistant/how-to-work.md:46, goals/run-at-scale.md:12, goals/run-at-scale.md:17, recipes/many-accounts.md:16, build/7-improve-it.md:20, build/index.md:37"
---
## Do
- Treat many accounts as a batch, after one single test run on one phone.
- Say this plan to the user up front.
## Why
- A mistake found on one test run costs one run; found in a batch it costs every account.
