---
id: rules/devices-fix-it-yourself
kind: rule
title: "Fix PC and phone-connection problems yourself"
summary: "Read for: phone connection problem, PC Agent problem, missing PC system, who fixes it"
rule:
  groups: [devices, asking]
  when: { tools: [get_host_deps, host_deps_action, device_detail, list_agent_diagnostics], codes: [] }
  level: text
  source: "devices/fix-on-the-pc.md:11, devices/fix-on-the-pc.md:17, devices/index.md:12, devices/index.md:14, devices/never-do.md:28, devices/host-deps.md:15, assistant/protocol-core.md:151"
---
## Do
- Fix every PC or phone-connection problem you can yourself: read the state, run the typed fix, use a terminal on that PC, install what is missing.
- Ask the user only for a touch on the phone, a prompt approval or a click only they can make.
## Don't
- Do not hand the user a fix you can do yourself.
## Why
- The user is not technical; the guide makes the assistant the one who repairs the PC side.
