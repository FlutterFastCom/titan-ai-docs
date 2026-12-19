---
id: rules/devices-diag-agent-id-from-detail
kind: rule
title: "Take the agent id for diagnostics from device_detail"
summary: "Read for: agent diagnostics, agent not found, agent id"
rule:
  groups: [devices, diagnosis]
  when: { tools: [device_detail, list_agent_diagnostics], codes: [agent_not_found] }
  level: text
  source: "devices/agent-diagnostics.md:18, devices/agent-diagnostics.md:22"
---
## Do
- Copy status.agentId from device_detail before calling list_agent_diagnostics.
- On agent_not_found, read the id again from device_detail.
## Why
- Only that field names the agent the diagnostics belong to; a guessed id finds nothing.
