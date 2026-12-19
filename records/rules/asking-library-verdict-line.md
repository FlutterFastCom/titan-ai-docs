---
id: rules/asking-library-verdict-line
kind: rule
title: "Tell the user the library verdict in one line"
summary: "Read for: library result, recommended library, entry accepted, entry not accepted"
rule:
  groups: [asking]
  when: { tools: [list_library_entries], codes: [] }
  level: text
  source: "build/8-enter-the-library.md:39"
---
## Do
- Tell the user the library verdict in one plain line, for example 'It's in the recommended library now' or 'It wasn't accepted: … I'll fix that and test again'.
## Why
- The user only needs to know whether it got in and what happens next.
