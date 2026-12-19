---
id: rules/diagnosis-proxy-dead
kind: rule
title: "Proxy does not answer: tell the user and ask them to check it"
summary: "Read for: user_proxy_dead, proxy dead, proxy not answering, pick another proxy"
rule:
  groups: [diagnosis, asking]
  when: { tools: [probe_user_proxy, list_user_proxies], codes: [user_proxy_dead] }
  level: refuse
  source: "explain/errors.md:60"
---
## Do
- Tell the user the proxy does not answer.
- Ask them to check it or pick another one.
## Why
- Runs through a dead proxy are refused, and only the user can repair or replace their proxy.
