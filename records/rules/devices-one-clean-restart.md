---
id: rules/devices-one-clean-restart
kind: rule
title: "Restart the PC Agent only the clean way"
summary: "Read for: restart the PC Agent, agent flapping, two agents, repair needed"
rule:
  groups: [devices]
  when: { tools: [get_host_deps], codes: [repair_needed] }
  level: text
  source: "cases/agent-connection.md:94, cases/agent-connection.md:114, cases/wda.md:62, cases/host-deps.md:86, cases/pc-and-ai-client.md:37, cases/pc-and-ai-client.md:39, cases/agent-install-and-update.md:56"
---
## Do
- To restart the PC Agent: do the running-work check, one clean stop, the start line, then read get_host_deps again.
## Don't
- Kill the agent, use Stop-Process or taskkill on it, or stop it by name.
## Why
- A hard kill or rapid relaunch makes the phone flap and can leave two copies on one pairing.
