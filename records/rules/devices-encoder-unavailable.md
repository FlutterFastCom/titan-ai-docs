---
id: rules/devices-encoder-unavailable
kind: rule
title: "Encoder unavailable: fix ffmpeg yourself"
summary: "Read for: encoder_unavailable, ffmpeg row, video encoding failed"
rule:
  groups: [devices, posting]
  when: { tools: [get_host_deps, host_deps_action], codes: [encoder_unavailable] }
  level: text
  source: "explain/codes-run-text-media.md:34"
---
## Do
- Read the ffmpeg row of get_host_deps and fix it with host_deps_action ffmpeg install, or as devices/host-deps says.
- If the row is ok, restart the PC Agent yourself once and read again.
## Don't
- Do not ask the user anything for this.
## Why
- The encoder lives on the PC, so the fix is yours; the user cannot help.
