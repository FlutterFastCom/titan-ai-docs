---
id: rules/devices-keep-pairing-no-new-code
kind: rule
title: "Keep the existing pairing"
summary: "Read for: pairing code, auth missing, auth invalid, agent sign-in"
rule:
  groups: [devices]
  when: { tools: [list_device_agent_updates], codes: [auth_missing, auth_invalid] }
  level: text
  source: "devices/agent-update.md:29, devices/device-states.md:54, devices/connect-a-phone.md:50, devices/connect-a-phone.md:53, cases/agent-connection.md:44"
---
## Do
- Keep the existing pairing through updates.
- On auth_missing or auth_invalid, check list_device_agent_updates and update first.
## Don't
- Make a new pairing code, or use Change computer or Replace, to refresh an update or sign-in problem.
## Why
- A new pairing code cuts the existing connection, and an update never needs one.
