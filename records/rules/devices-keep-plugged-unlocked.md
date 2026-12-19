---
id: rules/devices-keep-plugged-unlocked
kind: rule
title: "Device unavailable: read the phone, keep it plugged and unlocked"
summary: "Read for: device_unavailable, device_session_unavailable, step outcome unknown"
rule:
  groups: [devices, asking]
  when: { tools: [device_detail, get_device_screen], codes: [device_unavailable, device_session_unavailable] }
  level: text
  source: "explain/device-and-app-codes.md:39, explain/device-and-app-codes.md:51"
---
## Do
- Read device_detail, then get_device_screen.
- Tell the user to keep the phone plugged in and unlocked.
## Why
- The link may have dropped mid-action, so the screen shows what actually happened.
