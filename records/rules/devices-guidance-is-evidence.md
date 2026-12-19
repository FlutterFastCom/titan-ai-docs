---
id: rules/devices-guidance-is-evidence
kind: rule
title: "Read guidance hints as evidence for who acts"
summary: "Read for: guidance hint, check_phone_usb, reconnect_agent, ask_administrator, wait hint"
rule:
  groups: [devices, asking]
  when: { tools: [device_detail], codes: [check_phone_usb, reconnect_agent, ask_administrator] }
  level: text
  source: "devices/device-states.md:71, devices/device-states.md:72"
---
## Do
- Treat guidance hints as evidence: decide whether it needs a phone touch from the user or a PC fix from you.
- On check_phone_usb, check USB yourself first.
- On reconnect_agent, bring the agent back yourself.
- On wait, wait and read again.
## Why
- The hint names who can fix the problem; reading it as an instruction to the user hands them work you can do.
