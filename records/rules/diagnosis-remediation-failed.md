---
id: rules/diagnosis-remediation-failed
kind: rule
title: "After remediation_failed, re-read and take one fix for that row"
summary: "Read for: remediation_failed, probe_failed, PC fix failed, host deps action failed"
rule:
  groups: [diagnosis, devices]
  when: { tools: [get_host_deps, host_deps_action], codes: [remediation_failed, probe_failed] }
  level: text
  source: "devices/pasted-ai-prompt.md:65, devices/pasted-ai-prompt.md:66, devices/pasted-ai-prompt.md:73"
---
## Do
- On remediation_failed read get_host_deps again, then take one host_deps_action for that row or its terminal fix.
- On probe_failed read the PC locally, then apply the row's fix.
- On a generic or unknown result: re-read, read locally, then fix.
## Why
- A failed fix may have changed the PC's state; the fresh row says what is still wrong before you try again.
