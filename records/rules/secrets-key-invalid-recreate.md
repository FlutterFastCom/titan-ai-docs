---
id: rules/secrets-key-invalid-recreate
kind: rule
title: "Invalid API key: recreate it in Settings"
summary: "Read for: API key invalid, key rejected, MCP API keys, new key refused"
rule:
  groups: [secrets, asking]
  level: refuse
  source: "explain/errors.md:20"
---
## Do
- Ask the user to Recreate (or Create) the key in Settings → MCP API keys and update the connection.
- If a new key is refused too, send the user to Titan support.
## Why
- The server refuses every call with this key; only a new key from the user's settings fixes it.
