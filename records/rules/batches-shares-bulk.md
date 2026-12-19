---
id: rules/batches-shares-bulk
kind: rule
title: "Share or revoke in one bulk call"
summary: "Read for: share with many, revoke sharing, recipients"
rule:
  groups: [batches]
  when: { tools: [add_shares, remove_shares], codes: [] }
  level: text
  source: "tools/strategies.md:14"
---
## Do
- Share with or revoke all recipient UUIDs in one bulk operation.
## Don't
- Make one call per recipient.
## Why
- The tools take a list; one call per person is slower and can stop halfway.
