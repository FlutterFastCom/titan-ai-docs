---
id: rules/diagnosis-keep-newest-zip-only
kind: rule
title: "Keep only your newest zip; delete only your own previous one"
summary: "Read for: old zip, delete zip, TITAN-LOGS-ZIP, Desktop clutter"
rule:
  groups: [diagnosis]
  level: text
  source: "devices/collect-logs.md:90"
---
## Do
- After a new zip, delete the previous zip you made in this conversation.
## Don't
- Delete any path that no TITAN-LOGS-ZIP line of yours printed.
## Why
- One current zip avoids sending the manager stale logs, and deleting anything else could remove the user's files.
