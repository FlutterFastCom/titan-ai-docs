---
id: rules/devices-amds-fix-cases
kind: rule
title: "Windows: fix Apple Mobile Device Support by its state"
summary: "Read for: amds row, Apple Mobile Device Support, Windows phone missing, Get-Service"
rule:
  groups: [devices]
  when: { tools: [get_host_deps], codes: [] }
  level: text
  source: "devices/usb-service-windows.md:11, devices/usb-service-windows.md:20"
---
## Do
- On Windows read the amds row and Get-Service.
- Absent: winget install AppleMobileDeviceSupport, then sc.exe start (F5).
- Stopped: sc.exe start. Running but phone unseen: Restart-Service once after F6, then ask the user to replug.
## Why
- Windows sees iPhones only through this service, and each state has one fix.
