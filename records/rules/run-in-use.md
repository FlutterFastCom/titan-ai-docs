---
id: rules/run-in-use
kind: rule
title: "Wait or pick another when an account is in use"
summary: "Read for: account in use, busy account, resource in use, held by another run"
rule:
  groups: [run, accounts]
  level: refuse
  source: "build/5-run-it.md:41, build/5-run-it.md:42, explain/codes-batch-drafts.md:28, explain/codes-batch-drafts.md:29, explain/codes-batch-drafts.md:30, explain/errors.md:36, explain/errors.md:37"
---
## Do
- On account_in_use, wait or pick another account.
- On resource_in_use, read the named resource, then wait or pick another.
- In a batch, refresh the options (they exclude held accounts) and pick another or wait.
## Why
- Only one run may use an account at a time; two runs on one account would fight over its login.
