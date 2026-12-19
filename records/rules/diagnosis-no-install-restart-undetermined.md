---
id: rules/diagnosis-no-install-restart-undetermined
kind: rule
title: "Never install or restart over an undetermined host row"
summary: "Read for: host_dep_undetermined, row unknown, checking, host deps unknown"
rule:
  groups: [diagnosis, devices]
  when: { tools: [get_host_deps, wait_seconds, list_agent_diagnostics, host_deps_action], codes: [host_dep_undetermined] }
  level: text
  source: "cases/host-deps.md:95, cases/host-deps.md:96, cases/host-deps.md:97"
---
## Do
- Wait 30 seconds with wait_seconds and read get_host_deps again.
- Still unknown after two reads minutes apart: read list_agent_diagnostics without a device filter, then collect logs.
## Don't
- Install or restart anything over an undetermined host row.
## Why
- Undetermined means the PC has not finished checking; installing or restarting then can interrupt a working component.
