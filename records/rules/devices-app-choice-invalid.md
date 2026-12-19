---
id: rules/devices-app-choice-invalid
kind: rule
title: "Fix app choice and app list call errors"
summary: "Read for: app_choice_invalid, invalid_device_apps_request, app_catalog_unavailable"
rule:
  groups: [devices, diagnosis]
  when: { tools: [list_device_apps, set_device_app_choice], codes: [app_choice_invalid, invalid_device_apps_request, app_catalog_unavailable] }
  level: text
  source: "devices/installed-apps.md:52, devices/installed-apps.md:53, devices/installed-apps.md:55"
---
## Do
- On app_choice_invalid, read list_device_apps again and send a listed candidate.
- On invalid_device_apps_request, fix the call: send the app name, such as TikTok, never an identifier.
- On app_catalog_unavailable, wait and try once more.
## Why
- Each code names its own mistake; resending the same call gets the same refusal.
