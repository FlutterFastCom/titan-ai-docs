---
id: rules/devices-trust-steps
kind: rule
title: "Trust and Developer Mode are the user's touches"
summary: "Read for: trust pending, trust required, tap Trust, Developer Mode off, no trust prompt"
rule:
  groups: [devices, asking]
  when: { tools: [device_detail], codes: [trust_required, device_trust_pending, needs_trust, device_trust_required] }
  level: text
  source: "cases/agent-connection.md:46, cases/agent-connection.md:50, cases/agent-connection.md:51, cases/agent-connection.md:125, devices/connect-a-phone.md:67, devices/connect-a-phone.md:69"
---
## Do
- Ask the user to unlock the phone, tap Trust and enter the passcode, then connect again once.
- No prompt shown: ask them to unlock, unplug, plug back in and tap Trust.
- Only after that replug brought no prompt, ask for Reset Location & Privacy, saying what it resets, and get a yes.
## Why
- Only the user can approve Trust on the phone; the reset clears every trust on the phone, so it needs their yes.
