---
id: rules/diagnosis-transient-wait-retry-once
kind: rule
title: "Sign-in service outages: wait, read, retry once"
summary: "Read for: auth_not_configured, auth_profile_unavailable, api_key_unavailable, key check outage"
rule:
  groups: [diagnosis]
  when: { tools: [wait_seconds], codes: [auth_not_configured, auth_profile_unavailable, api_key_unavailable] }
  level: text
  source: "explain/codes-auth.md:11, explain/codes-auth.md:12, explain/errors.md:21"
---
## Do
- Wait with wait_seconds (at most 30 seconds per call), read the state, then retry once.
- Still failing after a few minutes: it is on Titan's side; tell the user only if it persists.
## Don't
- Ask the user for a new key during a key-check outage.
## Why
- The key is usually fine and the checker is briefly down; a new key would not help and puts a secret in the chat.
