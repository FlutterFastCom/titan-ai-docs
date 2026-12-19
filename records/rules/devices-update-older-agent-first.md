---
id: rules/devices-update-older-agent-first
kind: rule
title: "Update an older PC Agent before other fixes"
summary: "Read for: older agent, version-bound case, repair needed, update first"
rule:
  groups: [devices, diagnosis]
  when: { tools: [list_device_agent_updates], codes: [repair_needed, unknown_operation] }
  level: text
  source: "cases/phone-readiness.md:131, cases/phone-readiness-more.md:123, cases/agent-connection.md:44, cases/agent-connection.md:93, cases/agent-connection.md:132, cases/wda.md:127, cases/wda.md:136"
---
## Do
- For a version-bound case, check list_device_agent_updates and update an older agent first (running-work check first).
- Update only when an update is available.
## Why
- Many cases were fixed in newer agents, so other fixes on an old agent waste rounds.
