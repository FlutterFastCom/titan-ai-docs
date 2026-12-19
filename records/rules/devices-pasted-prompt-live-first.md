---
id: rules/devices-pasted-prompt-live-first
kind: rule
title: "Read the live state before answering a pasted prompt"
summary: "Read for: pasted prompt, prompt snapshot, already fixed"
rule:
  groups: [devices]
  when: { tools: [device_detail, get_host_deps], codes: [] }
  level: text
  source: "devices/pasted-ai-prompt.md:37"
---
## Do
- Always read the live state first, with device_detail for the UDID or get_host_deps, before answering a pasted prompt.
## Why
- The prompt is a snapshot from when it was copied, and the problem may already be fixed.
