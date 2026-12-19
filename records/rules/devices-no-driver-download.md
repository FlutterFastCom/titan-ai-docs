---
id: rules/devices-no-driver-download
kind: rule
title: "Never download the WinTun driver yourself"
summary: "Read for: wintun missing, driver download, WinTun row"
rule:
  groups: [devices]
  when: { tools: [get_host_deps], codes: [] }
  level: text
  source: "cases/host-deps.md:75"
---
## Do
- Reinstall the agent per the agent-update page, running-work check first.
## Don't
- Download the WinTun driver yourself.
## Why
- The row follows the sealed Python's verdict; a reinstall fixes it, a separate driver does not.
