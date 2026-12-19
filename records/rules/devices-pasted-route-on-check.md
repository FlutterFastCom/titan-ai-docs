---
id: rules/devices-pasted-route-on-check
kind: rule
title: "Route a pasted phone prompt on the check it names"
summary: "Read for: pasted phone prompt, check named in prompt, issue code"
rule:
  groups: [devices]
  when: { tools: [device_detail], codes: [] }
  level: text
  source: "devices/pasted-ai-prompt.md:44, devices/pasted-ai-prompt.md:55"
---
## Do
- Route a pasted phone prompt on the check it names, then read device_detail for the exact reason.
- For other quoted sentences, route on the issue code in device_detail.
## Why
- The named check points at the right page; device_detail gives the current reason behind it.
