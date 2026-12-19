---
id: rules/devices-disconnected-not-unplugged
kind: rule
title: "Disconnected means the agent is offline, not that the phone was unplugged"
summary: "Read for: freshness disconnected, phone shows disconnected, is the phone unplugged"
rule:
  groups: [devices, asking]
  level: text
  source: "devices/device-states.md:18"
---
## Do
- Read disconnected as the PC Agent being closed or offline, and fix the agent side.
## Don't
- Do not tell the user the phone was unplugged because its freshness says disconnected.
## Why
- Disconnected means there is no live agent connection; the phone may still be plugged in.
