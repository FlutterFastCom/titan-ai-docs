---
id: rules/devices-read-order
kind: rule
title: "Read in order before fixing a PC problem"
summary: "Read for: what to read first, PC problem, agent offline, log collector"
rule:
  groups: [devices, diagnosis]
  when: { tools: [device_detail, get_host_deps, list_agent_diagnostics], codes: [] }
  level: text
  source: "devices/fix-on-the-pc.md:30"
---
## Do
- Read first: device_detail, get_host_deps, and list_agent_diagnostics without a device filter for a PC problem.
- With a terminal, and no cause found or the agent offline, run the log collector and read STATE.json first, then the local evidence.
## Why
- The live reads usually name the cause; the collector is for when they cannot, and STATE.json summarizes the rest.
