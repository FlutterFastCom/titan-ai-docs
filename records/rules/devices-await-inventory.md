---
id: rules/devices-await-inventory
kind: rule
title: "Wait for the PC's phone list to recover"
summary: "Read for: await inventory recovery, phone list down, recovery hint"
rule:
  groups: [devices]
  when: { tools: [wait_seconds, device_detail], codes: [await_inventory_recovery] }
  level: text
  source: "cases/agent-connection.md:60"
---
## Do
- On recovery hint await_inventory_recovery, call wait_seconds 30 twice.
- If it persists, follow the phone-not-detected page.
## Why
- The PC's phone list often recovers by itself within a minute.
