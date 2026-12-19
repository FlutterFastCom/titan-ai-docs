---
id: rules/devices-media-root
kind: rule
title: "Keep all media in Desktop Titan Media"
summary: "Read for: media folder, select folder, copy files, rescan media"
rule:
  groups: [devices, posting]
  when: { tools: [get_media_library, select_media_folder, rescan_media], codes: [] }
  level: text
  source: "tools/media-confirmation.md:10, import/posts.md:15-19, import/posts.md:20-28"
---
## Do
- Read get_media_library first and use files already indexed on the right machine without asking.
- Keep all working files in Titan Media on the Desktop; create it and select it once with its full path as fallbackPath.
- Copy, never move, files into it, or ask the user to copy them; then rescan_media.
## Don't
- Switch the media root to wherever the files happen to be.
## Why
- The agent indexes one folder, so switching it breaks posts that point at files from the old one.
