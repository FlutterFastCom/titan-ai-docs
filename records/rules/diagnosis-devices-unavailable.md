---
id: rules/diagnosis-devices-unavailable
kind: rule
title: "On devices_unavailable, re-read reads, but never resend changes blindly"
summary: "Read for: devices_unavailable, phone list failed, device change unclear, Titan support"
rule:
  groups: [diagnosis, devices]
  when: { tools: [wait_seconds, list_devices, device_detail, device_action], codes: [devices_unavailable] }
  level: text
  source: "devices/index.md:31"
---
## Do
- For a read, wait with wait_seconds and read once more.
- For a change, read first; resend only if it clearly did not apply, else stop and tell the user it is unclear.
- Still failing after a few minutes: only Titan support can fix it.
## Why
- A change may have applied even though the answer was lost; resending it can do it twice.
