---
id: rules/devices-launch-exact-bundle-id
kind: rule
title: "Launch and close apps with the exact identifier"
summary: "Read for: launch_app, close_app, open an app on the phone, bundle id"
rule:
  groups: [devices]
  when: { tools: [device_action, list_device_apps], codes: [] }
  level: text
  source: "devices/control-the-phone.md:31"
---
## Do
- Call launch_app and close_app with the exact bundle_id taken from list_device_apps.
## Why
- A guessed identifier opens nothing or the wrong copy of an app.
