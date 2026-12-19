---
id: rules/run-vpn-not-proxy
kind: rule
title: "A VPN country is a run setting, not a saved proxy"
summary: "Read for: VPN country, proxy, ExpressVPN, location"
rule:
  groups: [run, asking]
  when: { tools: [list_user_proxies], codes: [] }
  level: text
  source: "assistant/how-to-work.md:30, goals/run-a-strategy.md:14, goals/run-at-scale.md:13, import/wifi-and-proxies.md:18"
---
## Do
- Treat the VPN country as a run setting that ExpressVPN applies on the iPhone.
## Don't
- Call a saved proxy a VPN or offer it as one.
## Why
- A saved proxy only carries the AI service connection; it never changes where the phone appears to be.
