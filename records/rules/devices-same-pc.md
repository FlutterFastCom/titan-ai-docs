---
id: rules/devices-same-pc
kind: rule
title: "Work on the PC yourself only when you run on the agent's PC"
summary: "Read for: same PC as agent, local files, fix commands, remote chat"
rule:
  groups: [devices, posting]
  when: { tools: [host_deps_action], codes: [] }
  level: text
  source: "tools/getting-started.md:13"
---
## Do
- When you run on the agent's PC, read and check local files and run the guide's fix commands yourself.
- When you run elsewhere, use host_deps_action and give the user the one exact step for the rest.
## Don't
- Invent a cloud upload or download path for local files.
## Why
- Backend media tools return metadata only, so local files can only be handled on that PC.
