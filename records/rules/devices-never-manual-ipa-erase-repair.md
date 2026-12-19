---
id: rules/devices-never-manual-ipa-erase-repair
kind: rule
title: "Never fix the automation link by hand-installing, erasing or re-pairing"
summary: "Read for: automation link broken, wrong_version, not_signed, verification_failed, supervised phone"
rule:
  groups: [devices]
  level: text
  source: "devices/automation-bridge.md:51, devices/device-states.md:48, cases/wda.md:72, cases/wda.md:137, cases/wda.md:155, devices/automation-bridge.md:42"
---
## Don't
- Never suggest installing an app file by hand (manual IPA) to fix the automation link.
- Never suggest erasing the phone or re-pairing it to fix the automation link.
- Never treat supervision as a reason to erase a phone.
## Why
- Titan installs and verifies the automation link itself; a hand-installed or re-paired setup bypasses that and loses the user's phone state for nothing.
