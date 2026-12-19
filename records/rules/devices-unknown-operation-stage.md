---
id: rules/devices-unknown-operation-stage
kind: rule
title: "Unknown operation: update the agent only at admission"
summary: "Read for: unknown_operation, agent too old, command not understood"
rule:
  groups: [devices, diagnosis]
  when: { tools: [device_detail, list_agent_diagnostics], codes: [unknown_operation] }
  level: text
  source: "explain/device-and-app-codes.md:65"
---
## Do
- At stage admission, update the PC Agent.
- At other stages, read fresh evidence (device_detail, list_agent_diagnostics) before updating.
## Why
- At admission the agent does not know the command, so it is too old; at later stages the cause may be something else.
