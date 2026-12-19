---
id: rules/devices-start-agent-one-copy
kind: rule
title: "Start the agent only when it is not running"
summary: "Read for: agent not running, start the agent, after install, relaunch"
rule:
  groups: [devices]
  level: text
  source: "devices/agent-update.md:26, devices/agent-update.md:79, devices/automation-bridge.md:24, devices/connect-a-phone.md:23, devices/connect-a-phone.md:49, devices/offline-or-flapping.md:20"
---
## Do
- Read the agent process before starting it; start it only if it is not running, and only one copy.
## Why
- Two copies on one pairing make the phone flap between connected and offline.
