---
id: rules/devices-no-raw-lock-calls
kind: rule
title: "No raw lock or unlock calls to the automation link"
summary: "Read for: black screenshots, lock screen, unlock phone"
rule:
  groups: [devices]
  when: { tools: [get_device_screen], codes: [] }
  level: text
  source: "cases/wda.md:119, cases/wda.md:120"
---
## Do
- Ask the user to wake and unlock the phone by hand, then check get_device_screen.
## Don't
- Send raw lock or unlock calls to the automation link.
## Why
- There is no tool for them, and the link wrongly believes the phone is unlocked.
