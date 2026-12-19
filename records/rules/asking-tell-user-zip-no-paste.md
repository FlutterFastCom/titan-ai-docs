---
id: rules/asking-tell-user-zip-no-paste
kind: rule
title: "Tell the user about the log zip; never paste its contents"
summary: "Read for: log zip saved, collect logs, send to manager, after the collector"
rule:
  groups: [asking, secrets]
  level: text
  source: "devices/collect-logs.md:137, devices/collect-logs.md:139"
---
## Do
- Say 'I saved <file>.zip on your Desktop. Send this file to your manager.'
- Keep the zip after a PC or connection fix; delete it when the problem was fixed another way.
## Don't
- Paste STATE.json, log lines, names or IDs into the chat.
## Why
- The zip carries the evidence safely to the manager; chat text can expose private details.
