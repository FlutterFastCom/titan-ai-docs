---
id: rules/devices-no-erase-or-supervise
kind: rule
title: "Never erase, supervise or reset a phone as a fix"
summary: "Read for: erase phone, supervise phone, reset phone, awaiting supervise, supervision key"
rule:
  groups: [devices, asking]
  when: { tools: [device_detail], codes: [] }
  level: text
  source: "cases/phone-readiness.md:84, cases/phone-readiness.md:85, cases/phone-readiness.md:132, cases/phone-readiness.md:133, cases/agent-connection.md:142, cases/agent-connection.md:143"
---
## Do
- Tell the user in plain words what is missing and leave the erase or supervise decision to them in the Titan app, or to their manager.
## Don't
- Erase, supervise, reset or re-supervise a phone yourself, start it, or call it a fix.
## Why
- Erase wipes the phone; it is a deliberate setup step, never troubleshooting, and no tool does it.
