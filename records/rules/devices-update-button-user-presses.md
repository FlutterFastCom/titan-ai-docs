---
id: rules/devices-update-button-user-presses
kind: rule
title: "The agent window's Update button is the user's"
summary: "Read for: Update now button, agent window update, update the agent"
rule:
  groups: [devices, asking]
  level: text
  source: "devices/agent-update.md:23"
---
## Do
- When the agent window offers Update to or Update now, ask the user to press it and confirm.
- With no such button, or when it fails, use the verified installer (G1).
## Don't
- Claim you can press the button yourself.
## Why
- You cannot press it; the agent closes and reopens on its own after it.
