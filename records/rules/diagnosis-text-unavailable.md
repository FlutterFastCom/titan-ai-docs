---
id: rules/diagnosis-text-unavailable
kind: rule
title: "Text generation unavailable: check the AI service and proxy"
summary: "Read for: text_generate_unavailable, AI text step failed, AI service down, key or balance"
rule:
  groups: [diagnosis, models]
  when: { tools: [list_adapters, probe_user_proxy, create_run], codes: [text_generate_unavailable] }
  level: text
  source: "explain/codes-run-text-media.md:21"
---
## Do
- Check the AI service with list_adapters and the proxy with probe_user_proxy, then run again.
- If the AI service is broken, ask the user to check its key or balance.
## Why
- The text step could not reach a working AI service; the usual causes are the service, its key or balance, or the proxy.
