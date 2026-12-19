---
id: rules/devices-responding-no-reinstall
kind: rule
title: "Do not reinstall an agent that is responding"
summary: "Read for: STATE.json agent.installed false, agent.responding true, reinstall PC Agent"
rule:
  groups: [devices]
  when: { tools: [get_host_deps], codes: [] }
  level: text
  source: "devices/collect-logs.md:98"
---
## Do
- Go by get_host_deps when the log state is ambiguous.
## Don't
- Do not reinstall the PC Agent when STATE.json shows agent.installed false but agent.responding true.
## Why
- A responding agent is working; the installed flag can miss a valid install, and a reinstall interrupts a live connection.
