---
id: rules/devices-lock-file-pairing-changed
kind: rule
title: "Keep lock files; re-read after a pairing change"
summary: "Read for: agent_pairing_changed, leftover lock file, pairing changed"
rule:
  groups: [devices, diagnosis]
  when: { tools: [get_host_deps], codes: [agent_pairing_changed] }
  level: text
  source: "devices/offline-or-flapping.md:42"
---
## Do
- On agent_pairing_changed, read get_host_deps again before interpreting it.
## Don't
- Do not delete a leftover lock file.
## Why
- The lock file guards the single agent; the pairing change may already be settled in the new read.
