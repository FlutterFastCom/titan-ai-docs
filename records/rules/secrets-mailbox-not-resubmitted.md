---
id: rules/secrets-mailbox-not-resubmitted
kind: rule
title: "Patch mailbox secrets; never read back hidden values"
summary: "Read for: replace a mailbox, change inbox password, hidden mailbox values, update mailbox"
rule:
  groups: [secrets, accounts]
  when: { tools: [write_resources], codes: [] }
  level: text
  source: "tools/resource-types.md:10"
---
## Do
- Send mailbox secret changes as a patch: leave a field out to keep it, send null to clear it.
## Don't
- Read back or resubmit hidden mailbox values.
## Why
- Hidden values are not shown to you, and resubmitting them risks wiping or exposing the secret.
