---
id: rules/build-vpn-connect
kind: rule
title: "VPN connect: one intent, success only on Protected and location"
summary: "Read for: connect VPN, ExpressVPN, VPN location, geo"
rule:
  groups: [build, devices]
  level: text
  source: "recipes/vpn-connect.md:12-27"
---
## Do
- Send one connect intent, then wait.
- Count success only when the app shows Protected AND the requested location.
- Test from another location than the requested one.
- Ask which location and whether ExpressVPN is installed and signed in.
## Don't
- Tap Connect repeatedly.
## Why
- A run that starts already connected proves nothing; only ExpressVPN is supported.
