---
id: rules/devices-rejected-diagnostics
kind: rule
title: "Command rejected: read the screen, then diagnostics"
summary: "Read for: device_rejected, device_command_rejected, diagnostic cause"
rule:
  groups: [devices, diagnosis]
  when: { tools: [get_device_screen, list_agent_diagnostics], codes: [device_command_rejected, device_rejected] }
  level: text
  source: "explain/device-and-app-codes.md:38, explain/device-and-app-codes.md:54"
---
## Do
- Read get_device_screen, then list_agent_diagnostics.
- For device_command_rejected, read diagnostic.cause and stage.
## Why
- The cause and stage say why the phone refused, which decides the fix.
