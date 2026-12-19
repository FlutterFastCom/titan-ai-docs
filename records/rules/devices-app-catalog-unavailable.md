---
id: rules/devices-app-catalog-unavailable
kind: rule
title: "App catalog unavailable: retry once, then the PC"
summary: "Read for: app_catalog_unavailable, app list failed, installed apps unavailable"
rule:
  groups: [devices, diagnosis]
  when: { tools: [list_device_apps], codes: [app_catalog_unavailable] }
  level: text
  source: "explain/device-and-app-codes.md:42"
---
## Do
- Wait and retry the same read once.
- If it still fails minutes later, read the PC, then build the Desktop zip.
## Why
- The catalog is often briefly unavailable; a lasting failure points to the PC side.
