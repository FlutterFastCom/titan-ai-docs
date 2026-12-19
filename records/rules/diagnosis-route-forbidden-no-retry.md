---
id: rules/diagnosis-route-forbidden-no-retry
kind: rule
title: "Do not retry an action a key cannot reach"
summary: "Read for: api_key_route_forbidden, not available through key, forbidden action"
rule:
  groups: [diagnosis]
  level: refuse
  source: "explain/errors.md:23, tools/recovery.md:31"
---
## Don't
- Retry an action that is not available through a key.
## Why
- The server refuses that route for every key; a retry gets the same refusal.
