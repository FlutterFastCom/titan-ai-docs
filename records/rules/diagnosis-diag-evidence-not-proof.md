---
id: rules/diagnosis-diag-evidence-not-proof
kind: rule
title: "Agent diagnostics are evidence, not proof a command ran"
summary: "Read for: agent diagnostics, did the command run, is the phone ready, diagnostic items"
rule:
  groups: [diagnosis, devices]
  when: { tools: [list_agent_diagnostics], codes: [] }
  level: text
  source: "devices/agent-diagnostics.md:13"
---
## Don't
- Treat agent diagnostics as proof that a command ran.
- Treat agent diagnostics as proof that a phone is ready.
## Why
- Diagnostics are what the PC Agent chose to report; readiness and results come from the device and run records.
