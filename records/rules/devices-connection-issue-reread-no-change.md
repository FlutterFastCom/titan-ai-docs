---
id: rules/devices-connection-issue-reread-no-change
kind: rule
title: "PC Agent page 'Connection issue': read again yourself"
summary: "Read for: connection issue, PC Agent page, status not refreshed"
rule:
  groups: [devices, asking]
  level: text
  source: "devices/agent-update.md:18"
---
## Do
- Read the status again yourself.
## Don't
- Change anything on the PC, or ask the user to re-read.
## Why
- It only means Titan could not refresh the status this time.
