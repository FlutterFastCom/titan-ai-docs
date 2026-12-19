---
id: rules/devices-update-busy-wait
kind: rule
title: "Agent is updating itself: wait"
summary: "Read for: update busy, agent updating, update state"
rule:
  groups: [devices]
  when: { tools: [wait_seconds], codes: [update_busy] }
  level: text
  source: "cases/agent-install-and-update.md:34, devices/agent-update.md:49, devices/agent-diagnostics.md:69"
---
## Do
- Wait about five minutes, then read the local update log.
## Don't
- Start the verified installer while the agent's own update is running.
## Why
- Starting a second install races the agent's own update.
