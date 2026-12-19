---
id: rules/secrets-never-repeat
kind: rule
title: "Never repeat a secret back to the user"
summary: "Read for: saved password, Wi-Fi password, API key, login code, import preview"
rule:
  groups: [secrets]
  when: { tools: [get_wifi, write_resources, read_run_transcript], codes: [] }
  level: text
  source: "assistant/how-to-work.md:64-65, assistant/protocol-core.md:145, import/import-a-file.md:29, import/import-a-file.md:37, import/wifi-and-proxies.md:15-16, build/1-content.md:42"
---
## Do
- Tell the user the key can read saved Wi-Fi passwords, so they should keep it private.
## Don't
- Repeat a stored password, Wi-Fi password, API key, token or login code, even when a tool, resource, strategy read or transcript returns it.
- Ask for an API key in the chat.
- Show passwords in an import preview.
## Why
- Chats can be read or shared; a repeated secret is a leaked secret.
