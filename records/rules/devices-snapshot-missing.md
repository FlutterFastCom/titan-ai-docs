---
id: rules/devices-snapshot-missing
kind: rule
title: "Snapshot missing: wait, read again, start the agent"
summary: "Read for: snapshot_missing, no phone report, guidance snapshot missing"
rule:
  groups: [devices]
  when: { tools: [device_detail, wait_seconds], codes: [snapshot_missing] }
  level: text
  source: "explain/device-and-app-codes.md:19"
---
## Do
- Call wait_seconds, then read device_detail again.
- If the snapshot is still missing for minutes, check yourself whether the PC Agent runs and start it.
## Don't
- Do not ask the user anything for this.
## Why
- A missing snapshot usually appears on the next report; if not, the agent is the cause and you can start it.
