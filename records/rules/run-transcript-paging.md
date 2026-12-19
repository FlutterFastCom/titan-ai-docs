---
id: rules/run-transcript-paging
kind: rule
title: "Page the run transcript to the end"
summary: "Read for: transcript, nextCursor, chat too large, transcript changed"
rule:
  groups: [run, diagnosis]
  when: { tools: [read_run_transcript, get_user_run_chat], codes: [transcript_changed] }
  level: text
  source: "build/6-check-the-result.md:15, tools/diagnose.md:13"
---
## Do
- Page read_run_transcript with nextCursor until it is null.
- On transcript_changed, start again without a cursor.
- Use read_run_transcript when get_user_run_chat is too large.
## Why
- A first page alone can miss the step that failed.
