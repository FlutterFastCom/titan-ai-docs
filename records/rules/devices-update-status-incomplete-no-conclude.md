---
id: rules/devices-update-status-incomplete-no-conclude
kind: rule
title: "Read agent update states correctly"
summary: "Read for: update required, advisory update, complete false"
rule:
  groups: [devices]
  when: { tools: [list_device_agent_updates], codes: [] }
  level: text
  source: "devices/agent-update.md:9, devices/agent-update.md:16, now/what-to-do-now.md:18"
---
## Do
- Treat update_required as must update, and advisory as fine for now.
## Don't
- Conclude anything when the update read says complete=false.
## Why
- complete=false means Titan could not decide, so it is neither proof of an update need nor of none.
