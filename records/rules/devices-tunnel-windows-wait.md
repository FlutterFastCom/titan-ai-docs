---
id: rules/devices-tunnel-windows-wait
kind: rule
title: "Windows: wait about 6 minutes for the tunnel after an agent restart"
summary: "Read for: tunnel paused, tunnel starting, after agent restart"
rule:
  groups: [devices, asking]
  when: { tools: [wait_seconds, device_detail], codes: [] }
  level: text
  source: "cases/tunnel.md:70, cases/tunnel.md:73"
---
## Do
- Wait up to about 6 minutes after an agent restart on Windows before restarting the tunnel.
## Don't
- Ask a person about the wait.
## Why
- On older Windows agents the tunnel comes back alone after a restart.
