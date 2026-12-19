---
id: rules/devices-no-terminal-ask-once
kind: rule
title: "No terminal: ask once for the logs with a short note"
summary: "Read for: no terminal on the PC, log collector failed twice, Linux logs, send logs to manager"
rule:
  groups: [devices, asking]
  level: text
  source: "devices/collect-logs.md:148, devices/collect-logs.md:151, devices/collect-logs.md:162"
---
## Do
- With no terminal, or after the log collector failed twice, give the user the filled command line or the log folders.
- Ask them once to run it, zip the result and send it to their manager.
- Add a note: system, version, time with time zone, what was tried, exit code.
## Why
- Without a terminal the user is the only one who can collect the logs; the note lets the manager read them without asking again.
