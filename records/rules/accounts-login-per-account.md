---
id: rules/accounts-login-per-account
kind: rule
title: "Several accounts on one phone need a login step each"
summary: "Read for: many accounts one phone, switch account, rotation"
rule:
  groups: [accounts, batches]
  level: text
  source: "goals/run-at-scale.md:116, recipes/many-accounts.md:12-16"
---
## Do
- Give each run a login step when several accounts share one phone, and clean up after it.
- Check each post landed on the right account.
## Why
- Without a login step every post comes from whichever account was already signed in.
