---
id: rules/secrets-recreate-warn-first
kind: rule
title: "Warn before recreating the API key"
summary: "Read for: lost API key, recreate key, revoke key, new connection key"
rule:
  groups: [secrets, asking]
  level: text
  source: "explain/settings-and-navigation.md:100, explain/settings-and-navigation.md:103"
---
## Do
- Tell the user first that recreating stops the old key at once, so every AI tool using it, you included, needs the new one.
- Use Revoke only when the key is no longer needed.
## Why
- Recreating cuts off this chat's own connection, so the user must be ready to update it.
