---
id: rules/devices-repeated-timeout-read-pc
kind: rule
title: "Repeated timeouts on a ready phone: read the PC first"
summary: "Read for: device_timeout, device_command_timeout, repeated timeouts"
rule:
  groups: [devices, diagnosis]
  when: { tools: [get_host_deps, list_agent_diagnostics], codes: [device_timeout, device_command_timeout] }
  level: text
  source: "explain/device-and-app-codes.md:37, explain/device-and-app-codes.md:49"
---
## Do
- On repeated timeouts on a ready phone, read the PC (devices/fix-on-the-pc) before building the Desktop zip.
## Why
- A ready phone that keeps timing out usually has a slow or overloaded PC; the zip comes after that is ruled out.
