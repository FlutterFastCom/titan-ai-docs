---
id: rules/devices-lastknown-never-ready
kind: rule
title: "Never call a last-known phone connected or ready"
summary: "Read for: lastKnown true, stale evidence, evidenceAgeMs, old phone status"
rule:
  groups: [devices, asking]
  when: { tools: [list_devices, device_detail, device_action], codes: [] }
  level: refuse
  source: "devices/device-states.md:23, devices/device-states.md:25"
---
## Do
- Tell the user how old the evidence is, for example last heard from it 20 minutes ago.
- Fix the agent side first (devices/offline-or-flapping).
## Don't
- Do not call a lastKnown phone connected or ready.
- Do not act on the phone until lastKnown is false and readiness is ready.
## Why
- The values shown are what the agent last reported, not what the phone is doing now, and Titan refuses phone commands on last-known evidence.
