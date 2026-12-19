---
id: rules/devices-host-dep-fix-yourself
kind: rule
title: "Missing PC system: read the row and fix it yourself"
summary: "Read for: host_dep_missing, host_dep_undetermined, missing PC system"
rule:
  groups: [devices]
  when: { tools: [get_host_deps, host_deps_action], codes: [host_dep_missing, host_dep_undetermined] }
  level: text
  source: "devices/device-states.md:55, devices/device-states.md:56"
---
## Do
- On host_dep_missing, read get_host_deps and fix that row yourself.
- On host_dep_undetermined, read again and act only on what the new read shows.
## Why
- Missing PC systems are PC fixes you can run; an undetermined row may already be fine, so a fix on it could break something.
