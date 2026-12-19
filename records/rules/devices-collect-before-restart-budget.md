---
id: rules/devices-collect-before-restart-budget
kind: rule
title: "Collect logs before the restart when the budget is spent"
summary: "Read for: restart budget exhausted, screenshot service down, collect logs first"
rule:
  groups: [devices, diagnosis]
  when: { tools: [get_host_deps], codes: [restart_budget_exhausted] }
  level: text
  source: "cases/host-deps.md:87, devices/host-deps.md:46, devices/host-deps.md:47, devices/pasted-ai-prompt.md:77"
---
## Do
- Collect the logs first, then do one clean agent restart.
## Why
- The restart wipes the evidence of why the service kept failing.
