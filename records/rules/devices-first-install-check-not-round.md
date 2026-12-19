---
id: rules/devices-first-install-check-not-round
kind: rule
title: "A first-install check is not a fix round"
summary: "Read for: first install, confirm install, api status"
rule:
  groups: [devices, diagnosis]
  level: text
  source: "devices/agent-update.md:82, devices/connect-a-phone.md:20"
---
## Do
- Confirm a first install on the agent's own status page, then go to pairing.
- Never count this check as a fix round.
## Why
- It is a normal setup step, not a failed attempt.
