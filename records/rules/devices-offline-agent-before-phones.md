---
id: rules/devices-offline-agent-before-phones
kind: rule
title: "All phones stale: look at the PC Agent first"
summary: "Read for: all phones stale, all phones disconnected, agent problem or phone problem"
rule:
  groups: [devices, diagnosis]
  when: { tools: [get_host_deps, list_devices], codes: [] }
  level: text
  source: "devices/offline-or-flapping.md:9, devices/offline-or-flapping.md:15"
---
## Do
- Compare get_host_deps with the phones' last report times.
- If all went stale at once, look at the PC Agent first, but check the process, the link and the report age before naming a cause.
## Why
- Phones going stale together point to the agent they share, not to each phone.
