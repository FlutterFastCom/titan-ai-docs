---
id: rules/devices-app-list-fresh
kind: rule
title: "Learn the app identifier from the phone's app list"
summary: "Read for: list_device_apps, launch_app, close_app, inventory_unavailable, is the app installed"
rule:
  groups: [devices]
  when: { tools: [list_device_apps, device_action], codes: [inventory_unavailable] }
  level: text
  source: "devices/installed-apps.md:19, devices/installed-apps.md:21, explain/device-and-app-codes.md:67"
---
## Do
- Use list_device_apps to learn the exact identifier before launch_app or close_app.
## Don't
- Do not treat an empty or missing app list as proof that an app is absent.
## Why
- The list can be unavailable for a moment (inventory_unavailable); an empty answer is not evidence.
