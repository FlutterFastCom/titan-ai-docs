---
id: rules/diagnosis-state-json-first
kind: rule
title: "Read the zip's STATE.json first and work through its checks"
summary: "Read for: STATE.json, read the zip, agent offline, no cause in cloud"
rule:
  groups: [diagnosis, devices]
  level: text
  source: "devices/collect-logs.md:30, devices/collect-logs.md:94, devices/collect-logs.md:120"
---
## Do
- Read STATE.json first and go through each fail or warn check.
- Run the collector again after each fix and read the new STATE.json.
## Why
- STATE.json is the PC's own summary of what is failing, which the cloud reads may not see when the agent is offline.
