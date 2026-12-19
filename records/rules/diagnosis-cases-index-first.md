---
id: rules/diagnosis-cases-index-first
kind: rule
title: "Match a device state or code to its case card before acting"
summary: "Read for: device state, host error code, phone symptom, case card, signal match"
rule:
  groups: [diagnosis, devices]
  when: { tools: [read_titan_guide, device_detail, get_host_deps, list_devices], codes: [] }
  level: text
  source: "cases/index.md:10, cases/index.md:28, cases/phone-readiness.md:9, cases/phone-readiness-more.md:9, cases/agent-connection.md:8, cases/wda.md:9, cases/host-deps.md:9, cases/tunnel.md:9"
---
## Do
- When a tool shows a readable state, code or symptom, read cases/index first.
- Open the one page its row names and apply the card whose Signal matches.
- Match the Signal before you act.
## Why
- Each case card is tied to an exact signal; acting on a similar-looking card applies the wrong fix.
