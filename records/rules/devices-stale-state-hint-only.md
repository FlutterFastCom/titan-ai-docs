---
id: rules/devices-stale-state-hint-only
kind: rule
title: "Treat a non-fresh agent state file as a hint only"
summary: "Read for: STATE.json not fresh, agent_state_file fresh false, old host dependencies"
rule:
  groups: [devices, diagnosis]
  level: text
  source: "devices/collect-logs.md:100"
---
## Do
- Read the live state with tools before acting on what a non-fresh state file says.
## Don't
- Do not treat host_dependencies or devices from a non-fresh agent state file as the current state.
## Why
- A state file that is not fresh describes the PC as it was, not as it is; acting on it fixes problems that may be gone.
