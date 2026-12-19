---
id: rules/devices-supervision
kind: rule
title: "Supervision required or unconfirmed"
summary: "Read for: supervision required, supervision unconfirmed, needs supervised phone"
rule:
  groups: [devices, asking]
  when: { tools: [create_run, device_detail], codes: [supervision_required, supervision_unconfirmed] }
  level: refuse
  source: "build/5-run-it.md:46, build/5-run-it.md:47"
---
## Do
- On supervision_required, tell the user to contact Titan support to have the phone supervised, then try again.
- On supervision_unconfirmed, reconnect the phone, wait for a fresh status and try again.
## Why
- The strategy needs a supervised iPhone; only Titan can supervise it, while unconfirmed only means the status is old.
