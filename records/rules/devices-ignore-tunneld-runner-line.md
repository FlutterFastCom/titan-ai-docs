---
id: rules/devices-ignore-tunneld-runner-line
kind: rule
title: "Ignore the tunneld runner line when counting agents"
summary: "Read for: count agent processes, two agents, single instance, process list"
rule:
  groups: [devices, diagnosis]
  level: text
  source: "cases/agent-connection.md:103, cases/agent-connection.md:113, cases/pc-and-ai-client.md:32, cases/pc-and-ai-client.md:34"
---
## Do
- Ignore the --internal-tunneld-runner line when counting agent processes.
- Treat two other agent lines as two copies running.
## Why
- The runner line is the agent's own tunnel helper, not a second agent.
