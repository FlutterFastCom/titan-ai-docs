---
id: rules/devices-relist-tools
kind: rule
title: "Re-list tools when phone control is missing"
summary: "Read for: tool missing, stale tool list, no get device screen"
rule:
  groups: [devices]
  when: { tools: [get_device_screen, device_action], codes: [] }
  level: text
  source: "tools/phone-control.md:10"
---
## Do
- Re-list the tools when your cached list lacks get_device_screen or device_action.
## Why
- Clients that cached an earlier tool list do not see the phone-control tools until they re-list.
