---
id: rules/devices-f8-fallback-tray
kind: rule
title: "Clean shutdown failed: ask the user to quit from the tray"
summary: "Read for: F8 shutdown failed, shutdown not 202, agent still answers, quit PC Agent"
rule:
  groups: [devices, asking]
  level: text
  source: "devices/fix-on-the-pc.md:118, devices/fix-on-the-pc.md:23"
---
## Do
- If the shutdown returns anything but 202, or the page still answers after 60 seconds, ask the user to quit Titan PC Agent from its tray icon.
- Wait until the page stops answering, then start it.
## Why
- Killing the agent is never allowed; the tray quit is the only other clean stop.
