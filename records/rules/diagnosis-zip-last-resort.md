---
id: rules/diagnosis-zip-last-resort
kind: rule
title: "Fix it yourself first; the log zip is the last resort"
summary: "Read for: collect logs, before the zip, send logs, fix first"
rule:
  groups: [diagnosis]
  when: { tools: [get_user_run, list_user_run_steps, read_run_transcript, list_agent_diagnostics, device_detail], codes: [] }
  level: text
  source: "devices/collect-logs.md:17"
---
## Do
- First fix it yourself by reading runs, steps, transcripts, screenshots, diagnostics and device records.
- Keep the zip for what neither you nor the user can fix.
## Why
- The zip goes to a person on Titan's side; anything you can fix from the tools is faster for the user and costs no one else.
