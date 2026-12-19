---
id: rules/diagnosis-manager-addon-only-named
kind: rule
title: "Add only what the manager named, with commands the guide gives"
summary: "Read for: manager asked for more, addon list, extra logs, manager request"
rule:
  groups: [diagnosis, secrets]
  when: { tools: [get_host_deps], codes: [] }
  level: text
  source: "devices/collect-logs.md:124, devices/collect-logs.md:125, devices/collect-logs.md:132"
---
## Do
- Run the standard collector line first.
- For extra asks, run only commands this guide or a get_host_deps row gives, and add only items the manager explicitly named.
## Don't
- Run a command the manager merely named, or run a fix as part of collecting.
- Add items to the zip on your own.
## Why
- The zip leaves the user's PC; adding more than was asked, or running unvetted commands, risks their data and their machine.
