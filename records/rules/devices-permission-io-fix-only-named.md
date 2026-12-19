---
id: rules/devices-permission-io-fix-only-named
kind: rule
title: "Permission or io causes: fix only what a page names"
summary: "Read for: cause permission, cause io, access refused"
rule:
  groups: [devices, diagnosis]
  when: { tools: [list_agent_diagnostics], codes: [] }
  level: text
  source: "devices/agent-diagnostics.md:63, devices/agent-diagnostics.md:64"
---
## Do
- Read the local log for what was refused or failed, and fix only what the host-deps page or another guide page names.
- Nothing matches: build the Desktop log zip.
## Why
- Guessing at permission fixes can weaken the PC's security or Titan's checks.
