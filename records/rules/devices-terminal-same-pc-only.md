---
id: rules/devices-terminal-same-pc-only
kind: rule
title: "Run terminal fixes only on the agent's own PC"
summary: "Read for: terminal fix, hostname check, same computer as PC Agent, first install"
rule:
  groups: [devices]
  when: { tools: [get_host_deps], codes: [] }
  level: text
  source: "devices/fix-on-the-pc.md:36, devices/fix-on-the-pc.md:42, devices/fix-on-the-pc.md:44, devices/connect-a-phone.md:16"
---
## Do
- Run terminal fixes only when your hostname matches platform.hostname from get_host_deps.
- If the hostname is empty or different, ask once: Am I running on the same computer as the Titan PC Agent?
- Run no terminal fix until the user says yes.
## Why
- A fix run on a different computer changes nothing for the phone and may change someone else's machine.
