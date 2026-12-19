---
id: rules/devices-linux-usbmuxd-restart
kind: rule
title: "Linux: restart usbmuxd; macOS: go to the logs"
summary: "Read for: usbmux row, Linux phone missing, macOS phone missing"
rule:
  groups: [devices]
  level: text
  source: "devices/phone-not-detected.md:36, devices/phone-not-detected.md:39"
---
## Do
- On Linux, restart usbmuxd (F5) after the check (F6) when the usbmux row is not ok or the phone is missing, then ask the user to replug.
- On macOS there is no mux fix: go to devices/collect-logs.
## Why
- On Linux the USB service can stall and a restart brings phones back; macOS runs its own service that Titan cannot restart.
