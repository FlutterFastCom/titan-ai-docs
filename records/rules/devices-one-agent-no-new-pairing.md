---
id: rules/devices-one-agent-no-new-pairing
kind: rule
title: "One PC Agent, one pairing; never make or share one yourself"
summary: "Read for: agent offline, pairing, agent_pairing_changed, not_paired, repair_needed"
rule:
  groups: [devices, secrets]
  level: text
  source: "devices/fix-on-the-pc.md:53, devices/never-do.md:11, devices/never-do.md:12, devices/never-do.md:13, devices/offline-or-flapping.md:28, devices/offline-or-flapping.md:41, cases/agent-connection.md:74"
---
## Do
- Guide the user through pairing one click at a time.
## Don't
- Do not run a second PC Agent or share a pairing between agents.
- Do not make a pairing code yourself, whether to refresh or to fix a failed restart.
- Do not touch, delete or send agent-session.json or the Titan folder.
## Why
- A new code cuts the existing connection, and two agents on one pairing make the phone flap; the sign-in file is the agent's identity.
