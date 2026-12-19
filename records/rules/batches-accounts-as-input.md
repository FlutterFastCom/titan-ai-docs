---
id: rules/batches-accounts-as-input
kind: rule
title: "Many accounts are an input plus a batch"
summary: "Read for: many accounts, accounts in steps, account list"
rule:
  groups: [batches, accounts]
  level: text
  source: "build/2-ai-steps.md:45"
---
## Do
- Handle many accounts as an account input plus a batch.
## Don't
- Write account names into the steps.
## Why
- Steps with accounts baked in cannot be reused and cannot spread across phones.
