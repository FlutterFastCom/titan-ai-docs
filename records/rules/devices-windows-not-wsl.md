---
id: rules/devices-windows-not-wsl
kind: rule
title: "Run Windows commands in PowerShell, not WSL"
summary: "Read for: Windows terminal, PowerShell, WSL"
rule:
  groups: [devices]
  level: text
  source: "devices/fix-on-the-pc.md:43"
---
## Do
- Run Windows command lines in PowerShell on Windows itself.
## Don't
- Do not run them inside WSL.
## Why
- WSL is a separate Linux system that cannot see the Windows PC Agent or the phone's USB.
