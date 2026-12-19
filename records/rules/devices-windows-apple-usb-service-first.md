---
id: rules/devices-windows-apple-usb-service-first
kind: rule
title: "On Windows install Apple Mobile Device Support first"
summary: "Read for: Windows install, Apple Mobile Device Support, before pairing, phone not seen on Windows"
rule:
  groups: [devices]
  level: text
  source: "devices/connect-a-phone.md:33, devices/connect-a-phone.md:35"
---
## Do
- On every Windows PC, install Apple Mobile Device Support yourself right after the PC Agent installer and before pairing (devices/usb-service-windows).
## Why
- Windows cannot see an iPhone over USB without Apple's service, so pairing fails until it is installed.
