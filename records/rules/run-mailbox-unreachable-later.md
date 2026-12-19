---
id: rules/run-mailbox-unreachable-later
kind: rule
title: "Run again later when the mailbox cannot be reached"
summary: "Read for: inbox unreachable, login code, mailbox down"
rule:
  groups: [run, diagnosis]
  level: text
  source: "explain/codes-run-email.md:19"
---
## Do
- Run again later.
- Escalate to Titan only if it repeats for several accounts.
## Why
- A mailbox that cannot be reached is usually a short outage on the mail provider's side.
