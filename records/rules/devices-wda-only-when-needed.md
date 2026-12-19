---
id: rules/devices-wda-only-when-needed
kind: rule
title: "Set up the automation link only when it is needed"
summary: "Read for: WDA not ready, can the strategy start, iOS 18, run readiness"
rule:
  groups: [devices, run]
  when: { tools: [get_strategy_run_readiness], codes: [] }
  level: text
  source: "devices/automation-bridge.md:13"
---
## Do
- Check get_strategy_run_readiness first; if the strategy can start, run it and say nothing about the automation link.
- Set it up only when the strategy or an iPhone below iOS 18 needs it.
## Why
- On iOS 18 and later most strategies need no automation link, so its state is not a problem.
