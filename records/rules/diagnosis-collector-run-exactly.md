---
id: rules/diagnosis-collector-run-exactly
kind: rule
title: "Run the log collector line exactly as written"
summary: "Read for: collect logs, log collector, build zip, collector command"
rule:
  groups: [diagnosis, devices]
  level: text
  source: "devices/collect-logs.md:11, devices/collect-logs.md:14, devices/collect-logs.md:47"
---
## Do
- Run the collector line exactly as written, changing only <server>, <request>, presets and addon.
## Don't
- Collect files, folders or command output yourself.
- Run the collector through an administrator prompt (F5) or inside WSL.
## Why
- The collector scrubs secrets and keeps the zip to the PC's logs; hand-collected files skip that scrub, and it only reads so needs no admin.
