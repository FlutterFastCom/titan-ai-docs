---
id: rules/diagnosis-fix-prompt-pin
kind: rule
title: "Fix behaviour at the exact prompt the run used"
summary: "Read for: fix AI behaviour, wrong AI step, edit prompt, transcript full"
rule:
  groups: [diagnosis, build]
  when: { tools: [read_run_transcript, get_prompt_part, create_prompt_part_version, create_run], codes: [] }
  level: text
  source: "tools/diagnose.md:13"
---
## Do
- Locate the exact prompt pin the run used, from its full transcript.
- Edit that prompt with the authoring tools, then start a new run without asking.
## Why
- The run used a pinned prompt version; editing any other copy changes nothing in what failed.
