---
id: rules/devices-keep-awake-picker-music
kind: rule
title: "Photo picker or music failed: keep the phone awake and run again"
summary: "Read for: picker_capture_failed, music_panel_unavailable, photos not picked"
rule:
  groups: [devices, posting]
  when: { tools: [device_detail], codes: [picker_capture_failed, music_panel_unavailable] }
  level: text
  source: "explain/codes-run-text-media.md:28, explain/codes-run-text-media.md:33"
---
## Do
- Check the phone with device_detail and run again.
- Tell the user to keep the phone unlocked and awake while it picks photos and posts.
## Why
- These steps need a lit, unlocked screen; a phone that dims mid-step loses the picker or music panel.
