---
id: rules/diagnosis-one-zip-before-restart
kind: rule
title: "One zip covers all before it; build it before any restart"
summary: "Read for: how many zips, another zip, restart agent, old logs"
rule:
  groups: [diagnosis, devices]
  level: text
  source: "devices/collect-logs.md:39, devices/collect-logs.md:40"
---
## Do
- Let one zip cover every problem and failed run before it; build another only for a later problem.
- Run the collector before any further restart.
## Why
- Old agent run logs are deleted oldest-first once they pass a size budget, so a restart can lose the evidence.
