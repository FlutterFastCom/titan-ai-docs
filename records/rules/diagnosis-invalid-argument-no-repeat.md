---
id: rules/diagnosis-invalid-argument-no-repeat
kind: rule
title: "Cause invalid_argument has nothing to fix; zip if it repeats"
summary: "Read for: invalid_argument, agent cause, command cause"
rule:
  groups: [diagnosis, devices]
  when: { tools: [list_agent_diagnostics], codes: [invalid_argument] }
  level: text
  source: "devices/agent-diagnostics.md:59"
---
## Do
- Build the Desktop zip if cause invalid_argument repeats.
## Don't
- Fix or repeat anything for a single cause invalid_argument.
## Why
- The current agent does not emit this cause, so there is nothing on the PC to fix; a repeat needs Titan's side.
