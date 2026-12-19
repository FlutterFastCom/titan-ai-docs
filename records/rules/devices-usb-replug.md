---
id: rules/devices-usb-replug
kind: rule
title: "USB service stalled: wait, restart once, then replug"
summary: "Read for: mux stalled, usb detached, service running no phone"
rule:
  groups: [devices, asking]
  when: { tools: [wait_seconds, get_host_deps, device_detail], codes: [] }
  level: text
  source: "cases/usb-and-trust.md:48, cases/usb-and-trust.md:49, cases/usb-and-trust.md:50"
---
## Do
- Wait for the agent's own mux restarts with wait_seconds 30 twice.
- Still not seen: restart the service once after the running-work check.
- Then ask the user to unplug and replug the unlocked phone.
## Why
- Current agents restart a stalled USB service themselves; a replug is the user step that comes last.
