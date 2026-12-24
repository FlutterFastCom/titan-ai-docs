---
id: rules/build-forbidden-tools
kind: rule
title: "Never use the old phone tools in a new strategy"
summary: "Read for: forbidden tools, install_app, connect_vpn, raw tools, press_back, tool_not_enabled, new strategy tools"
rule:
  groups: [build]
  when: { tools: [create_tool_set], codes: [] }
  level: text
  source: "build/2-ai-steps.md:34-46"
---
## Do
- Do the work of those tools with an AI step that taps on screenshots and checks the result.
- To empty a text field use `clear_field_without_a11y`, not `clear_field`.
- To go back use `tap_by_pct` on the visible back or close button, or `swipe_by_pct` from the left edge.
## Don't
- Use install_app, connect_vpn, share_photos, share_photos_to_tiktok, cycle_airplane_mode, dismiss_alert, clear_field, raw_* or reset_network_settings in a new strategy.
- Use tap, fill, swipe, press_back, list_elements, analyze_screen, search_with_spotlight or select_newest_photos in any strategy, also when an older tool set still holds them.
## Why
- The first group is outside Titan's base tool table for new strategies; the second is never given to the AI on the phone, so its calls are refused.
