---
id: rules/devices-no-store-app
kind: rule
title: "No Store app for the Apple USB service on Windows"
summary: "Read for: Apple Mobile Device Service, amds missing, Apple Devices app"
rule:
  groups: [devices]
  when: { tools: [get_host_deps], codes: [] }
  level: text
  source: "cases/usb-and-trust.md:39, cases/usb-and-trust.md:40, cases/usb-and-trust.md:41, devices/usb-service-windows.md:37, devices/usb-service-windows.md:38, devices/usb-service-windows.md:39"
---
## Do
- Install and start the Apple USB service with the install and start lines, each through the approved-command step.
- Always ask the user to approve the administrator prompt.
## Don't
- Suggest the Microsoft Store Apple Devices app.
## Why
- The Store app cannot register the Apple Mobile Device Service.
