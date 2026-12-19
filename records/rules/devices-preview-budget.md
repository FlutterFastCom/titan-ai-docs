---
id: rules/devices-preview-budget
kind: rule
title: "Read phone previews within a bounded retry budget"
summary: "Read for: phone preview, thumbnail, no frame yet, live viewer"
rule:
  groups: [devices]
  when: { tools: [screen_thumb_jpeg, screen_latest_jpeg, wait_seconds], codes: [screen_frame_absent] }
  level: text
  source: "tools/getting-started.md:25, tools/recovery.md:23"
---
## Do
- Use screen_thumb_jpeg for a cold preview.
- On screen_frame_absent retry with wait_seconds, at most 12 reads in 120 seconds; stop at the first image or a known not-ready cause.
- Report the preview as unconfirmed when the budget runs out.
- Use screen_latest_jpeg only when a live viewer already streams.
## Why
- The thumbnail warms the stream while the latest-frame read never does; an unbounded retry loop wastes the device budget.
