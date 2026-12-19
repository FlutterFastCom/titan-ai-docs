---
id: rules/accounts-profile-missing
kind: rule
title: "Send a missing profile to the Titan administrator"
summary: "Read for: profile missing, account not set up, administrator"
rule:
  groups: [accounts, asking]
  level: refuse
  source: "explain/codes-auth.md:18"
---
## Do
- Ask the user to have their Titan administrator check the account.
## Why
- The Titan account has no profile and only an administrator can create it.
