---
id: rules/devices-confirm-update-by-version
kind: rule
title: "Confirm an agent update by its version"
summary: "Read for: agent updated, update installed, update failed, agent version"
rule:
  groups: [devices, diagnosis]
  when: { tools: [list_devices, list_agent_diagnostics], codes: [] }
  level: text
  source: "devices/agent-diagnostics.md:48, devices/agent-update.md:36, tools/diagnose.md:15, cases/agent-install-and-update.md:27, cases/agent-install-and-update.md:28"
---
## Do
- Confirm an agent update by agentRelease.currentVersion in list_devices.
- If the version is unchanged, read the PC's local update log.
## Don't
- Wait for agent_update_installed or agent_update_failed diagnostic codes.
## Why
- Current agents never send those codes; update outcomes stay in the local update log.
