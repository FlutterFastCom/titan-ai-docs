---
id: rules/devices-rate-limited-wait
kind: rule
title: "Agent rate limited: just wait"
summary: "Read for: rate limited, agent slowed down, local status"
rule:
  groups: [devices]
  level: text
  source: "cases/agent-connection.md:66"
---
## Do
- When the agent's local status reads rate_limited, wait; there is nothing to fix.
## Why
- Titan asked the agent to slow down; it recovers by itself.
