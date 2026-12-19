---
id: rules/devices-running-offline-check
kind: rule
title: "Agent running but offline: read its log and the network"
summary: "Read for: agent running but offline, auth_missing, auth_invalid, repair_needed"
rule:
  groups: [devices, diagnosis]
  level: text
  source: "devices/offline-or-flapping.md:25"
---
## Do
- If the agent runs but is offline, read its status and live log for sign-in or network errors, and check the network.
## Why
- A running agent that cannot reach Titan has a sign-in or network cause; restarting it does not help.
