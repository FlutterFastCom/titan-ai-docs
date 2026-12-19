---
id: rules/devices-wda-waiting-not-fault
kind: rule
title: "Waiting for manager or Apple is not a fault"
summary: "Read for: setup requested, waiting for approval, Apple registration"
rule:
  groups: [devices, asking]
  when: { tools: [device_detail], codes: [wda_assignment_missing] }
  level: text
  source: "devices/agent-diagnostics.md:40, devices/automation-bridge.md:38, devices/connect-a-phone.md:76"
---
## Do
- Tell the user manager approval usually takes up to 24 hours and Apple registration 12 to 72 hours.
## Don't
- Treat waiting for manager approval or Apple registration as a fault, or try to repair it.
## Why
- Nothing is broken while the request is in review; a repair attempt only adds noise.
