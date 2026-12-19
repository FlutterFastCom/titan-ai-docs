---
id: rules/posting-no-screenshots-ask-mixed
kind: rule
title: "Pick only real content from the media folder"
summary: "Read for: media folder mixed, which photos to post, screenshots in media, choose files"
rule:
  groups: [posting]
  when: { tools: [get_media_library], codes: [] }
  level: text
  source: "assistant/how-to-work.md:46, goals/run-a-strategy.md:16"
---
## Do
- When the media folder holds mixed files, ask which photos to use, naming them by file name.
## Don't
- Post screenshots, test files or anything that is obviously not content.
- Pick files yourself from everything in the folder.
## Why
- A wrong file posted to a real account is public and hard to undo; only the user knows which files are content.
