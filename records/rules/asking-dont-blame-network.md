---
id: rules/asking-dont-blame-network
kind: rule
title: "A failed network check does not blame the user's network"
summary: "Read for: network check fails, server unreachable, VPN or firewall, offline phone"
rule:
  groups: [asking, diagnosis]
  level: text
  source: "devices/offline-or-flapping.md:29"
---
## Don't
- Blame the user's network, VPN or firewall when the network check fails.
## Why
- The check only shows the server could not be reached at that moment; it does not prove a user-side fault.
