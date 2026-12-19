---
id: rules/devices-no-kill-unidentified
kind: rule
title: "Do not kill unknown processes or restart in a loop"
summary: "Read for: port conflict, stuck process, kill process, restart loop"
rule:
  groups: [devices]
  level: text
  source: "devices/fix-on-the-pc.md:51, devices/never-do.md:17"
---
## Don't
- Do not kill a process by name or a listener you have not identified.
- Do not restart in a loop.
## Why
- An unidentified process may belong to the user or to Titan's own tunnel, and loops hide the real cause.
