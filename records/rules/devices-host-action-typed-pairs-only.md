---
id: rules/devices-host-action-typed-pairs-only
kind: rule
title: "Send only the five typed host fixes"
summary: "Read for: host deps action, unsupported dep action, install pmd3, restart tunneld"
rule:
  groups: [devices]
  when: { tools: [host_deps_action], codes: [unsupported_dep_action] }
  level: refuse
  source: "cases/host-deps.md:103, cases/host-deps.md:105, cases/host-deps.md:107, devices/fix-on-the-pc.md:34, devices/pasted-ai-prompt.md:65"
---
## Do
- Send host_deps_action only as tunneld start or restart, or install for pmd3, sidecar_deps or ffmpeg.
- After an unsupported_dep_action refusal, use the row's own page; nothing was changed and no person needs asking.
## Why
- The agent has typed fixes only for those five pairs and refuses any other.
