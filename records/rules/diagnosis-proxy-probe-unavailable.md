---
id: rules/diagnosis-proxy-probe-unavailable
kind: rule
title: "Proxy check unavailable is not a dead proxy: wait and check again"
summary: "Read for: user_proxy_probe_unavailable, proxy check failed, is my proxy dead"
rule:
  groups: [diagnosis, accounts]
  when: { tools: [probe_user_proxy, wait_seconds], codes: [user_proxy_probe_unavailable] }
  level: text
  source: "explain/codes-run-tools.md:17"
---
## Do
- Wait with wait_seconds, then run probe_user_proxy again.
- Escalate only if it keeps failing.
## Don't
- Tell the user the proxy is dead.
## Why
- The checker itself could not answer; the proxy may be fine.
