---
id: rules/devices-ui-url-base
kind: rule
title: "Use the address in ui-url.txt for agent calls"
summary: "Read for: agent status call, agent shutdown, ui-url.txt, 127.0.0.1:47615"
rule:
  groups: [devices]
  level: text
  source: "devices/fix-on-the-pc.md:83, devices/fix-on-the-pc.md:88"
---
## Do
- Use the trimmed address in ui-url.txt instead of http://127.0.0.1:47615 when the file is present.
## Why
- The agent may run on another port, and ui-url.txt records the one it actually uses.
