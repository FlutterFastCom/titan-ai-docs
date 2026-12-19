---
id: rules/diagnosis-policy-unavailable-conclude-nothing
kind: rule
title: "When the agent version cannot be read, conclude nothing yet"
summary: "Read for: policy unavailable, version unknown, agent version, update check"
rule:
  groups: [diagnosis, devices]
  when: { tools: [device_detail, list_device_agent_updates], codes: [] }
  level: text
  source: "cases/agent-install-and-update.md:21, cases/agent-install-and-update.md:22"
---
## Do
- When agentRelease is policy_unavailable, conclude nothing and read again later.
- When it is version_unknown, read again, then update the PC Agent.
## Why
- Titan could not decide or could not read the version; that is no evidence the agent is outdated.
