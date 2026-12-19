---
id: rules/devices-reason-unknown-order
kind: rule
title: "Reason unknown: read everything, one check, then the zip"
summary: "Read for: reason_unknown, unknown phone problem, two failed rounds"
rule:
  groups: [devices, diagnosis]
  when: { tools: [device_detail, list_agent_diagnostics], codes: [reason_unknown] }
  level: text
  source: "explain/device-and-app-codes.md:23"
---
## Do
- Read every part of device_detail, then list_agent_diagnostics, then the PC.
- Ask at most one small hands-on check.
- Still unknown after two failed rounds: build the Desktop log zip.
## Why
- With no named reason, evidence has to come from every read; the zip lets someone else find what the reads missed.
