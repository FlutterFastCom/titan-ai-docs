---
id: rules/devices-never-add-device-page
kind: rule
title: "Never send the user to the Add device page"
summary: "Read for: connecting a phone, Add device page, web app phone setup"
rule:
  groups: [devices, asking]
  level: text
  source: "devices/connect-a-phone.md:80"
---
## Don't
- Do not send the user to the web app's Add device page to connect a phone.
## Why
- Phones are connected through the PC Agent; that page does not connect a phone and only confuses the user.
