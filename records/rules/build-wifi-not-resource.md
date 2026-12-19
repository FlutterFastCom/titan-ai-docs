---
id: rules/build-wifi-not-resource
kind: rule
title: "Save Wi-Fi with create_wifi, not as a resource"
summary: "Read for: save Wi-Fi, Wi-Fi network, wifi resource"
rule:
  groups: [build, devices]
  when: { tools: [create_wifi, write_resources], codes: [] }
  level: text
  source: "build/1-content.md:28"
---
## Do
- Save a Wi-Fi network with create_wifi.
## Don't
- Write a Wi-Fi network as a resource.
## Why
- Wi-Fi is not a resource type in Titan; it has its own tool.
