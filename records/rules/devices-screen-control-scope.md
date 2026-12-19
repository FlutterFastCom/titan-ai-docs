---
id: rules/devices-screen-control-scope
kind: rule
title: "Use screen control for a stuck screen, not connection problems"
summary: "Read for: phone on wrong screen, run stuck, tap or Home, connection problem"
rule:
  groups: [devices]
  when: { tools: [get_device_screen, device_action], codes: [] }
  level: text
  source: "devices/index.md:15"
---
## Do
- Use screen control (tap, Home, close app) when a phone or a run is stuck on the wrong screen.
## Don't
- Do not use screen control to fix connection problems.
## Why
- Taps cannot repair a tunnel or USB problem, and they need a working connection to begin with.
