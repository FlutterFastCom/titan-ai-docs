---
id: rules/run-read-settings-as-default
kind: rule
title: "Offer last run settings as the default"
summary: "Read for: VPN country, captions, run settings, like last time"
rule:
  groups: [run, asking]
  when: { tools: [list_user_presets, list_user_runs], codes: [] }
  level: text
  source: "assistant/how-to-work.md:29, goals/run-a-strategy.md:13, goals/run-at-scale.md:13"
---
## Do
- Read the newest saved run settings and the recent runs before asking anything.
- Offer what you found as the default, for example "Belarus like last time?"
## Don't
- Ask for a VPN country, captions or other settings you can read yourself.
## Why
- The user already chose these once; asking again wastes their time and invites a different answer by mistake.
