---
id: rules/devices-direct-usb-data-cable
kind: rule
title: "Plug the iPhone in directly with a data cable"
summary: "Read for: adding a phone, USB detached, charge-only cable, USB hub"
rule:
  groups: [devices, asking]
  level: text
  source: "devices/connect-a-phone.md:57"
---
## Do
- Tell the user to connect the iPhone directly with a USB data cable, with no hub and no charge-only cable, and to unlock it.
- If the phone still does not appear, follow devices/phone-not-detected.
## Why
- Hubs and charge-only cables pass power but not data, so the PC never sees the phone.
