---
id: rules/devices-app-names
kind: rule
title: "Use catalog app names in strategies, bundle IDs in phone actions"
summary: "Read for: launch app, bundle id, app name, which app identifier"
rule:
  groups: [devices, build]
  when: { tools: [list_device_apps, device_action], codes: [] }
  level: text
  source: "tools/diagnose.md:11"
---
## Do
- Get the exact bundle ID of an installed app from list_device_apps.
- Give a strategy's launch_app a catalog app_name; give device_action launch and close a bundle_id.
## Don't
- Put a bundle ID in a strategy launch_app step.
## Why
- The two take different identifiers, and the wrong one fails the step.
