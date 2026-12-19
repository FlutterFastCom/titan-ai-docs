---
id: rules/asking-developer-mode-steps
kind: rule
title: "Walk the user through turning on Developer Mode"
summary: "Read for: Developer Mode off, developer mode check fails, switch missing, restart phone"
rule:
  groups: [asking, devices]
  level: text
  source: "cases/wda.md:163, cases/wda.md:165"
---
## Do
- Ask the user: Settings, Privacy & Security, Developer Mode, turn it on, restart, confirm.
- Read the phone again 3 minutes later.
- If the switch never appears, ask the user's manager.
## Why
- Developer Mode can only be turned on by hand on the phone and needs a restart to take effect.
