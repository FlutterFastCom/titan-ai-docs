---
id: rules/devices-wda-keep-plugged-let-retry
kind: rule
title: "Let the automation link setup retry by itself"
summary: "Read for: automation link installing, automation link failed, keep phone plugged"
rule:
  groups: [devices, asking]
  level: text
  source: "devices/automation-bridge.md:25, devices/automation-bridge.md:28"
---
## Do
- Tell the user to keep the phone plugged in, unlocked and awake.
- Let Titan's automatic retries finish, including one upgrade-collision reinstall, before calling it failed.
## Why
- Titan installs and retries by itself, usually within seconds; stepping in early breaks the retry.
