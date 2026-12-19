---
id: rules/batches-preview-reserves-nothing
kind: rule
title: "A passing preview reserves nothing"
summary: "Read for: preview passed, start refused, phone in use, driver in use"
rule:
  groups: [batches]
  when: { tools: [preview_queue, create_and_start_queue], codes: [run_queue_worker_in_use, run_queue_driver_in_use] }
  level: refuse
  source: "goals/run-at-scale.md:21-23"
---
## Do
- Expect the start to still return run_queue_worker_in_use or run_queue_driver_in_use after a passing preview, and handle it then.
## Why
- Preview reserves no phone and no account; another batch can take them in between.
