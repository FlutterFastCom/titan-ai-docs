---
id: rules/devices-presence-uncertain
kind: rule
title: "Presence uncertain: run the cable check before asking"
summary: "Read for: presence_uncertain, phone presence unclear, check cable"
rule:
  groups: [devices, asking]
  when: { tools: [device_detail], codes: [presence_uncertain] }
  level: text
  source: "explain/codes-run-tools.md:36"
---
## Do
- Check device_detail and, with a terminal, the cable check of devices/phone-not-detected.
- Ask the user to check the cable or unlock only when that check shows no phone or you have no terminal.
## Why
- Uncertain presence is often resolved by the check itself, so the user is asked only when it is needed.
