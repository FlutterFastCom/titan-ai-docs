---
id: rules/diagnosis-no-cause-say-plainly
kind: rule
title: "With no recorded cause, say so and read the phone and PC"
summary: "Read for: no recorded cause, platform unclear, no refusal code, empty diagnostics"
rule:
  groups: [diagnosis]
  when: { tools: [list_agent_diagnostics, device_detail, get_host_deps], codes: [] }
  level: text
  source: "goals/fix-a-failed-run.md:46-48, devices/agent-diagnostics.md:85, devices/agent-diagnostics.md:87"
---
## Do
- Say plainly that Titan has no recorded cause.
- Read the phone and PC evidence and fix what you can (devices/fix-on-the-pc).
## Don't
- Invent a cause to fill the gap.
## Why
- An honest 'no recorded cause' plus real evidence beats a confident guess; it is also what qualifies the run for the log zip.
