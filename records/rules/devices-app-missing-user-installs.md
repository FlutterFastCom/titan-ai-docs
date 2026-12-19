---
id: rules/devices-app-missing-user-installs
kind: rule
title: "A missing app is installed by the user"
summary: "Read for: app not installed, install app, App Store, vpn app missing"
rule:
  groups: [devices, asking]
  when: { tools: [list_device_apps], codes: [app_not_installed, vpn_effect_unconfirmed, inventory_unavailable, device_command_rejected, install_app_store_id_missing] }
  level: text
  source: "cases/phone-readiness.md:112, cases/phone-readiness.md:113, cases/phone-readiness.md:115, devices/installed-apps.md:50, devices/agent-diagnostics.md:46, explain/device-and-app-codes.md:43"
---
## Do
- Confirm the app is missing with list_device_apps; an unreadable list is not proof.
- Ask the user to install it from the App Store by hand and sign in, then list the apps again.
## Don't
- Claim you can install apps on the phone or add an App Store entry.
## Why
- No tool installs App Store apps; only the user can, on the phone.
