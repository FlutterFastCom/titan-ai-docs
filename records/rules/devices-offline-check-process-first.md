---
id: rules/devices-offline-check-process-first
kind: rule
title: "PC Agent Offline: check the local process first"
summary: "Read for: PC Agent Offline, Home Disconnected, agent not running"
rule:
  groups: [devices]
  level: text
  source: "devices/connect-a-phone.md:51"
---
## Do
- When the PC Agent page says Offline or Home says Disconnected, check the local process (F7) before deciding whether to start it.
## Why
- Offline can mean a running agent that lost its link; starting a second copy on top of it causes flapping.
