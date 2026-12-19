---
id: rules/devices-never-remove-user-python
kind: rule
title: "Never remove the user's own Python"
summary: "Read for: system_python_on_path, another Python on PATH, python conflict"
rule:
  groups: [devices]
  level: text
  source: "devices/collect-logs.md:110"
---
## Don't
- Do not remove the user's Python when another Python is on PATH.
## Why
- The user's Python belongs to them and other software; Titan ships its own and does not need theirs gone.
