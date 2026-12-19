---
id: rules/posting-file-reference-exact
kind: rule
title: "Copy the media fileReference exactly as returned"
summary: "Read for: build a post, fileReference, post items, post refused shape"
rule:
  groups: [posting]
  when: { tools: [write_resources, get_media_library], codes: [] }
  level: refuse
  source: "import/posts.md:39-44"
---
## Do
- Copy each item's fileReference from get_media_library exactly: kind, machineFingerprint and contentHash, nothing else.
- Give a post 1 to 9 items so it can be posted.
## Don't
- Send the whole library item as the file.
- Add name, path, mediaType or any other library field to the file reference.
## Why
- The server refuses a file reference with an extra or missing member, and native posting only admits 1 to 9 items.
