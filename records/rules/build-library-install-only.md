---
id: rules/build-library-install-only
kind: rule
title: "Submit only install and uninstall releases to the library"
summary: "Read for: recommended library, submit library entry, which strategies enter, library"
rule:
  groups: [build]
  when: { tools: [submit_library_entry], codes: [] }
  level: text
  source: "build/8-enter-the-library.md:13, build/index.md:25, goals/build-a-strategy.md:88, build/8-enter-the-library.md:27"
---
## Do
- Submit every install or uninstall release you built and tested to the recommended library yourself, without asking.
## Don't
- Submit posting, media handoff, VPN or settings strategies.
## Why
- Only install and uninstall results can be proven by Titan's own app check; others have no library entry.
