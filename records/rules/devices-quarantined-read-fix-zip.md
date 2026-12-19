---
id: rules/devices-quarantined-read-fix-zip
kind: rule
title: "Quarantined phone: read why, fix, then the zip"
summary: "Read for: quarantined, phone quarantined, why is the phone blocked"
rule:
  groups: [devices, diagnosis]
  when: { tools: [list_agent_diagnostics], codes: [] }
  level: text
  source: "devices/device-states.md:37, devices/device-states.md:62"
---
## Do
- On quarantined, read why with list_agent_diagnostics and the local check (F7).
- Fix the cause, then build the Desktop log zip.
## Why
- Quarantined means the built-in recovery gave up, so the cause needs a fix and the zip keeps the evidence.
