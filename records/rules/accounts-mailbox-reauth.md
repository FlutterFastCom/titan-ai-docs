---
id: rules/accounts-mailbox-reauth
kind: rule
title: "Tell the user the mailbox access must be updated"
summary: "Read for: mailbox sign in failed, reauth, email password changed"
rule:
  groups: [accounts, asking]
  level: text
  source: "explain/codes-run-email.md:18"
---
## Do
- Tell the user Titan cannot sign in to the mailbox and its password or access must be updated.
## Don't
- Try to fix the mailbox access yourself.
## Why
- Only the user can give the new password or access.
