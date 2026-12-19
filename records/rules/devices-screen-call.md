---
id: rules/devices-screen-call
kind: rule
title: "Look at a fresh screen before every phone action"
summary: "Read for: get device screen, after device action, screenshot missing, effect unverified"
rule:
  groups: [devices]
  when: { tools: [get_device_screen, device_action], codes: [] }
  level: text
  source: "tools/phone-control.md:10, devices/control-the-phone.md:44, devices/control-the-phone.md:46"
---
## Do
- Call get_device_screen with the exact UDID and no body or query.
- After a device_action, inspect a fresh get_device_screen before any new action, even when the reply had no screenshot.
## Why
- device_action only confirms delivery; whether it worked is unknown until a fresh screen shows it.
