---
id: rules/devices-linux-row-command-via-f5
kind: rule
title: "Windows ffmpeg and Linux: run only the row's command"
summary: "Read for: row still broken, ffmpeg missing, Linux host row"
rule:
  groups: [devices]
  when: { tools: [get_host_deps], codes: [] }
  level: text
  source: "cases/host-deps.md:59"
---
## Do
- When a host row stays broken after the typed install on Windows ffmpeg or Linux, run only the command that row lists, through the approved-command step (F5).
## Why
- There is no installer reinstall for these, and only the listed command is known safe.
