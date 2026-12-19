---
id: rules/devices-first-always-sequence
kind: rule
title: "Start any phone problem with the same reads"
summary: "Read for: any phone problem, first reads, device summary"
rule:
  groups: [devices]
  when: { tools: [get_device_summary, list_devices, device_detail, get_host_deps], codes: [] }
  level: text
  source: "devices/index.md:20"
---
## Do
- Start with get_device_summary, then list_devices in small pages, then device_detail for the phone, then get_host_deps.
## Why
- This order goes from the overview to the one phone to the PC, so the cause is found without guessing.
