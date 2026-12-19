---
id: rules/secrets-no-logs-ids-in-chat
kind: rule
title: "Keep log lines, IDs and the UI token out of the chat"
summary: "Read for: reading local logs, F8 shutdown, UI token, log lines"
rule:
  groups: [secrets, asking]
  level: text
  source: "devices/fix-on-the-pc.md:84, devices/fix-on-the-pc.md:98"
---
## Don't
- Paste log lines, names or IDs into the chat.
- Show the PC Agent's UI token.
## Why
- Logs and the token carry private details; the token lets anyone control the PC Agent.
