---
id: rules/devices-media-confirm
kind: rule
title: "Confirm a media selection or rescan by new evidence only"
summary: "Read for: media rescan, confirm media, select media folder, new files indexed"
rule:
  groups: [devices, posting]
  when: { tools: [select_media_folder, rescan_media, get_media_library, wait_seconds], codes: [] }
  level: text
  source: "tools/media-confirmation.md:12, tools/getting-started.md:19, import/posts.md:29-35"
---
## Do
- Take a get_media_library baseline for that machine just before select or rescan.
- For unattended selection give a checked absolute fallbackPath.
- Confirm only by a new root or a new hash absent from the baseline; otherwise say accepted, completion unconfirmed.
- Read back at most 12 times in 120 seconds, wait_seconds 10 between reads.
## Don't
- Restart a request that is still in flight or resend it automatically.
- Leave out the path in an unattended selection.
## Why
- A 202 only means accepted; without a path a native picker opens and waits or fails when nobody is there.
