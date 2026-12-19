---
id: rules/build-pick-from-list
kind: rule
title: "Pick a missing choice from its list tool"
summary: "Read for: adapter not found, preset not found, proxy not found, wifi not found"
rule:
  groups: [build, run]
  when: { tools: [list_adapters, list_adapter_options, list_user_presets, list_user_proxies, list_wifis], codes: [adapter_not_found, preset_not_found, user_proxy_not_found, wifi_not_found] }
  level: text
  source: "explain/codes-run-tools.md:14, explain/codes-run-tools.md:15, explain/codes-run-tools.md:16, explain/codes-run-tools.md:18"
---
## Do
- On a missing choice, pick an existing one from its list tool (AI service, run settings, proxy, Wi-Fi).
- If no AI service exists, ask the user to add one in Titan first.
## Why
- The chosen item does not exist or is not the user's; the list shows what they really have.
