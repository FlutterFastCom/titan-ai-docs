---
id: rules/diagnosis-log-zip-when
kind: rule
title: "When to build the Desktop log zip without asking"
summary: "Read for: log zip, collect logs, send to manager, two failed rounds, could not fix"
rule:
  groups: [diagnosis, devices]
  level: text
  source: "assistant/protocol-core.md:151, goals/fix-a-failed-run.md:54-64, devices/collect-logs.md:31, devices/collect-logs.md:35, devices/collect-logs.md:19, cases/phone-readiness.md:105"
---
## Do
- Build the Desktop log zip (devices/collect-logs) without asking, and tell the user to send it to their manager.
- Build it after you fixed a PC or phone-connection problem yourself, with what you found and fixed.
- Build it when a phone or PC problem is still there after two failed rounds on the same problem; each wait-and-read on update_busy counts as a round.
- Build it for a failed run you could not fix whose cause is not removable on the user's side.
- Stop restarting things once the zip is due.
## Why
- The zip carries the PC's logs to Titan's side, which must fix what neither you nor the user can; restarts can delete the old logs it needs.
