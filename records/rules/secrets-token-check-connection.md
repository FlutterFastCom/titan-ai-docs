---
id: rules/secrets-token-check-connection
kind: rule
title: "Bad connection token: check the key in connection settings"
summary: "Read for: expired token, invalid token, missing token, connection not set up"
rule:
  groups: [secrets, asking]
  level: refuse
  source: "explain/codes-auth.md:16"
---
## Do
- Tell the user the connection is not set up correctly and to check the key in their connection settings.
## Why
- The server refuses calls with a bad token; only the user can fix the key their client sends.
