---
id: rules/devices-installer-elevated-no-silent
kind: rule
title: "Run the installer elevated, never silently"
summary: "Read for: run installer, administrator prompt, silent install"
rule:
  groups: [devices]
  level: text
  source: "devices/agent-update.md:75, devices/agent-update.md:77"
---
## Do
- Run the installer elevated with the user approving the prompt; on Windows the user clicks through the window.
## Don't
- Add silent install switches.
## Why
- The user must see and approve what is installed on their PC.
