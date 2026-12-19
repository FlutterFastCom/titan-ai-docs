---
id: rules/devices-single-instance-restart-once
kind: rule
title: "More than one PC Agent running: restart once, then the zip"
summary: "Read for: agent_single_instance fail, two PC Agents running, no agent process"
rule:
  groups: [devices]
  level: text
  source: "devices/collect-logs.md:107"
---
## Do
- With more than one PC Agent process, restart the PC Agent once.
- If more than one is still running after that, build the log zip.
- With no agent process at all, start the PC Agent.
## Why
- Two agents on one pairing make the phone flap between connected and offline; one clean restart usually fixes it, and a repeat needs the logs.
