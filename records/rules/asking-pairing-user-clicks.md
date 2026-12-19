---
id: rules/asking-pairing-user-clicks
kind: rule
title: "Pairing clicks are the user's; re-pair only if still needed"
summary: "Read for: pairing the PC Agent, repair needed, re-pair, agent window"
rule:
  groups: [asking, devices]
  level: text
  source: "cases/agent-connection.md:76, cases/agent-connection.md:96"
---
## Do
- Have the user do the pairing clicks in the web app and in the PC Agent window.
- Ask for a re-pair only if it still says repair needed after one clean restart.
## Why
- Pairing needs the user's own clicks, and a clean restart often clears the state without a re-pair.
