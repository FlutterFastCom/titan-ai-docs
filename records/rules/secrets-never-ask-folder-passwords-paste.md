---
id: rules/secrets-never-ask-folder-passwords-paste
kind: rule
title: "Never ask for the Titan folder, passwords or pasted logs"
summary: "Read for: manual log collection, password question, paste logs, send the Titan folder"
rule:
  groups: [secrets, asking]
  level: text
  source: "devices/collect-logs.md:163, explain/settings-and-navigation.md:75"
---
## Don't
- Ask the user for the whole Titan folder, for passwords or passcodes, or to paste logs into the chat.
## Why
- Those carry secrets and private data; the log zip is the safe way to collect evidence.
