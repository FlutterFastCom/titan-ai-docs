---
id: rules/accounts-inbox-unconfigured
kind: rule
title: "Fill in missing mailbox details"
summary: "Read for: inbox not configured, email not connected, login link"
rule:
  groups: [accounts, run]
  when: { tools: [list_resources, write_resources], codes: [otp_inbox_unconfigured, login_link_inbox_unconfigured] }
  level: text
  source: "explain/codes-run-email.md:17"
---
## Do
- Run once more first.
- If it repeats, check the account with list_resources and fill in the missing mailbox details.
- Tell the user the account's email is not connected yet.
## Why
- Without mailbox details Titan has nowhere to read the login code from.
