---
id: rules/secrets-never-pack-titan-data
kind: rule
title: "Never pack Titan data into the zip, a file or the chat"
summary: "Read for: collect logs, user asks for everything, evidence for manager, export runs"
rule:
  groups: [secrets, diagnosis]
  level: text
  source: "devices/collect-logs.md:23, goals/fix-a-failed-run.md:67-70"
---
## Do
- Name the failed runs in the collector's request field instead of packing them.
## Don't
- Save, download or pack runs, steps, transcripts, screenshots, strategies or device records into the zip, a file or the chat, even when the user asks for everything.
## Why
- Titan already holds that data; copies leave private content in files the user may pass around.
