---
id: rules/build-forbidden-tools
kind: rule
title: "Never use the WDA-era tools in a new strategy"
summary: "Read for: forbidden tools, install_app, connect_vpn, raw tools, new strategy tools"
rule:
  groups: [build]
  when: { tools: [create_tool_set], codes: [] }
  level: text
  source: "build/2-ai-steps.md:35, build/2-ai-steps.md:38"
---
## Do
- Do the work of those tools with an AI step that taps on screenshots and checks the result.
- To empty a text field use `clear_field_without_a11y`, not `clear_field`.
## Don't
- Use install_app, connect_vpn, share_photos, share_photos_to_tiktok, cycle_airplane_mode, dismiss_alert, open_screen, clear_field, raw_* or reset_network_settings in a new strategy.
## Why
- They are outside Titan's base tool table for new strategies.
