---
id: rules/devices-no-terminal-start-agent
kind: rule
title: "No terminal: ask the user to start the agent once"
summary: "Read for: agent offline, no terminal, start PC Agent, second copy"
rule:
  groups: [devices, asking]
  level: text
  source: "devices/offline-or-flapping.md:38, cases/agent-connection.md:106, cases/agent-connection.md:116, cases/pc-and-ai-client.md:39"
---
## Do
- With no terminal, ask the user to start the PC Agent from the Start menu, Applications or as shown.
- Ask them not to open a second copy.
## Why
- Without a terminal only the user can start it, and a second copy causes flapping.
