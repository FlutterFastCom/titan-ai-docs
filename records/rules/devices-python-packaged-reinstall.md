---
id: rules/devices-python-packaged-reinstall
kind: rule
title: "Fix Titan's Python by reinstalling the agent"
summary: "Read for: python row broken, get_host_deps python, install Python"
rule:
  groups: [devices]
  when: { tools: [get_host_deps], codes: [] }
  level: text
  source: "devices/host-deps.md:22"
---
## Do
- On Windows or macOS, fix the python row by reinstalling the PC Agent (devices/agent-update).
- On Linux, run the row's own command (F5).
## Don't
- Do not install a separate Python, pip, Homebrew or winget package for it.
## Why
- Titan ships its own Python inside the installer; a separate one is not used and can confuse the PC.
