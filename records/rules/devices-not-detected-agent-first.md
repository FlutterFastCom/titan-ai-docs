---
id: rules/devices-not-detected-agent-first
kind: rule
title: "Phone missing: check the PC Agent first"
summary: "Read for: phone missing, phone not detected, agent connected"
rule:
  groups: [devices]
  when: { tools: [get_host_deps], codes: [] }
  level: text
  source: "devices/phone-not-detected.md:9, devices/phone-not-detected.md:13"
---
## Do
- First make sure the PC Agent is connected with a fresh report.
- If it is not, follow devices/offline-or-flapping.
## Why
- Without a live agent no phone can be seen, so cable checks come after.
