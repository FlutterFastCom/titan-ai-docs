---
id: rules/accounts-mailbox-before-account
kind: rule
title: "Write the mailbox before the account that uses it"
summary: "Read for: mailbox, mailboxId, import with email"
rule:
  groups: [accounts]
  when: { tools: [write_resources], codes: [] }
  level: text
  source: "import/accounts.md:26-27, build/1-content.md:23, tools/resource-types.md:10"
---
## Do
- Put the mailbox item before the account in the same write.
- Use the mailbox's new resourceId as the account's mailboxId.
## Why
- The account must point at a mailbox that already exists in the same write.
