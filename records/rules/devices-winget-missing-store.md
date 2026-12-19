---
id: rules/devices-winget-missing-store
kind: rule
title: "winget missing: install App Installer from the Store"
summary: "Read for: winget not recognized, App Installer, Microsoft Store"
rule:
  groups: [devices, asking]
  level: text
  source: "devices/usb-service-windows.md:29"
---
## Do
- If winget is not recognized, open App Installer in the Microsoft Store and ask the user to press Install.
- Then retry step 1.
## Why
- winget comes with App Installer, and only the user can press Install in the Store.
