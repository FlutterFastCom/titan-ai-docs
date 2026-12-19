---
id: rules/asking-user-surfaces-only
kind: rule
title: "Send the user only to their own surfaces"
summary: "Read for: fix advice, where the user can act, editing server data, database change"
rule:
  groups: [asking]
  level: text
  source: "assistant/how-to-work.md:69-70"
---
## Don't
- Tell the user to edit databases, files inside Titan or anything on the server.
- Point the user anywhere but the web app, their PC with the PC Agent, and their iPhones.
## Why
- Those three are the only places the user can reach; any other advice is a dead end.
