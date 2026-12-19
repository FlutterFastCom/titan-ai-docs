---
id: rules/devices-stuck-stage-fix-yourself
kind: rule
title: "Watch a new phone to ready and fix a stuck stage yourself"
summary: "Read for: new phone not ready, stage stuck, phone setup progress"
rule:
  groups: [devices]
  when: { tools: [list_devices, device_detail], codes: [] }
  level: text
  source: "devices/connect-a-phone.md:73"
---
## Do
- Watch list_devices and device_detail until the new phone is ready.
- If a stage is stuck for more than a few minutes, open the matching devices page and fix it yourself.
## Why
- Most setup stages finish on their own; one that stalls has a known cause on its own page.
