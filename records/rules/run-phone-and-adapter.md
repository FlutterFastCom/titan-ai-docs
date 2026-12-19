---
id: rules/run-phone-and-adapter
kind: rule
title: "Pick a ready phone and the AI service before a run"
summary: "Read for: which phone, ready phone, AI service, run readiness"
rule:
  groups: [run, devices]
  when: { tools: [get_strategy_run_readiness, list_devices, list_adapter_options], codes: [] }
  level: text
  source: "goals/run-a-strategy.md:28-31"
---
## Do
- Pick a phone that is ready; with several ready phones ask which one or offer a batch.
- Check get_strategy_run_readiness before starting.
- With exactly one AI service available, use it without asking.
## Why
- A run on a phone that is not ready fails at once; asking about the only AI service is a needless question.
