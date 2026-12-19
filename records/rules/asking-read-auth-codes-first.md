---
id: rules/asking-read-auth-codes-first
kind: rule
title: "Read the auth codes page before asking the user"
summary: "Read for: auth error, connection key problem, sign-in code, other auth codes"
rule:
  groups: [asking, diagnosis]
  when: { tools: [read_titan_guide], codes: [] }
  level: text
  source: "explain/errors.md:22"
---
## Do
- For an auth code not listed on the errors page, read explain/codes-auth for its exact meaning before asking the user anything.
## Why
- Some auth codes are temporary and need no new key; asking first can send the user on a pointless errand.
