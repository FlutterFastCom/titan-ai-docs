---
id: rules/devices-app-choice
kind: rule
title: "Ask which app copy to use, then set it once"
summary: "Read for: app_choice_required, two copies of an app, which TikTok, set_device_app_choice"
rule:
  groups: [devices, asking]
  when: { tools: [set_device_app_choice, list_device_apps], codes: [app_choice_required, app_choice_invalid, device_rejected] }
  level: refuse
  source: "devices/installed-apps.md:39, devices/installed-apps.md:40, devices/installed-apps.md:42, devices/installed-apps.md:44, devices/installed-apps.md:51, tools/diagnose.md:11, cases/phone-readiness.md:122"
---
## Do
- On app_choice_required, read list_device_apps.
- When you cannot tell which copy to use, ask in plain words, offer the previous one, and if unsure have the user open each.
- Call set_device_app_choice once with a candidate exactly as listed, then start the action again.
## Why
- Titan refuses to guess between copies of an app; the choice decides which account the run uses.
