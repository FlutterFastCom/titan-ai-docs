---
id: rules/devices-wifi-proxy-import
kind: rule
title: "Add Wi-Fi networks and proxies one by one"
summary: "Read for: import Wi-Fi, import proxies, probe proxy, proxy busy"
rule:
  groups: [devices, secrets]
  when: { tools: [list_wifis, create_wifi, create_user_proxy, probe_user_proxy, wait_seconds], codes: [user_proxy_probe_busy] }
  level: text
  source: "import/wifi-and-proxies.md:11-22"
---
## Do
- Read list_wifis first and skip networks already saved; create the rest one by one.
- Probe each new proxy; treat unavailable as not proven dead.
- On user_proxy_probe_busy wait the time it states, then probe again.
- Report which proxies do not answer, but leave them saved.
## Don't
- Repeat a stored Wi-Fi password back to the user.
## Why
- Neither is a batch resource, and a proxy that did not answer now may still work later, so the user decides about it.
