---
id: rules/devices-linux-no-installer-stop
kind: rule
title: "No published installer: say so and stop"
summary: "Read for: Linux agent, no installer, release null"
rule:
  groups: [devices, asking]
  when: { tools: [get_host_deps], codes: [] }
  level: text
  source: "devices/agent-update.md:43, devices/agent-update.md:60, devices/connect-a-phone.md:39"
---
## Do
- On Linux, or when no installer row is published, say that no installer is published and stop.
- Tell the user to ask whoever gave them Titan.
## Don't
- Invent a Linux installer or download path.
## Why
- There is no published installer to verify, and an unverified one may be unsafe.
