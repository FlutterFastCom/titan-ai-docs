---
id: rules/diagnosis-release-unavailable-wait
kind: rule
title: "Agent release policy unavailable: wait and read again"
summary: "Read for: agent_release_policy_unavailable, agent update check, 429, no release"
rule:
  groups: [diagnosis, devices]
  when: { tools: [list_device_agent_updates, wait_seconds], codes: [agent_release_policy_unavailable] }
  level: text
  source: "devices/agent-update.md:57"
---
## Do
- On 429 or 503 agent_release_policy_unavailable wait, then read again.
## Don't
- Treat it as a version mismatch or as 'no release'.
## Why
- Titan could not answer the release question just now; it says nothing about the installed agent.
