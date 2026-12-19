---
id: rules/devices-pairing-wait-check
kind: rule
title: "During pairing confirm the code once and wait"
summary: "Read for: pairing a PC Agent, Connecting, pairing code, confirm code"
rule:
  groups: [devices, asking]
  when: { tools: [get_host_deps, list_devices], codes: [] }
  level: text
  source: "devices/connect-a-phone.md:45, devices/connect-a-phone.md:47"
---
## Do
- Tell the user to confirm the pairing code once and wait.
- Check get_host_deps and list_devices after each click.
## Don't
- Do not make a new pairing code while one is still connecting.
## Why
- A new code cancels the one in progress, so the user ends up confirming codes that no longer work.
