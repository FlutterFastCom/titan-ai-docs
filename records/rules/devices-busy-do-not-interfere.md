---
id: rules/devices-busy-do-not-interfere
kind: rule
title: "Leave a busy phone alone"
summary: "Read for: phone busy, lifecycle busy, action running"
rule:
  groups: [devices, run]
  when: { tools: [device_detail], codes: [] }
  level: text
  source: "cases/phone-readiness.md:26"
---
## Don't
- Interfere with a phone that is busy doing an action, unless a run is stuck on it.
## Why
- The phone is doing real work; interrupting it can break that action.
