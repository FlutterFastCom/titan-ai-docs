---
id: rules/devices-no-terminal-give-one-line
kind: rule
title: "No terminal: give the user one exact step"
summary: "Read for: no terminal on the agent PC, user runs the fix, one command line"
rule:
  groups: [devices, asking]
  level: text
  source: "devices/fix-on-the-pc.md:37, devices/tunnel-down.md:36, devices/usb-service-windows.md:34, devices/agent-update.md:87, devices/connect-a-phone.md:21"
---
## Do
- With no terminal on that PC, give the user the one exact step or command line.
- Read the state again after they run it.
## Why
- One exact line is easy to run and easy to check; a list or a vague step gets skipped or mistyped.
