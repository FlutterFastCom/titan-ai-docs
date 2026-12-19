---
id: rules/asking-only-missing-plain-words
kind: rule
title: "Ask only for missing values and fill them yourself"
summary: "Read for: run inputs, missing values, saved content, filling run settings"
rule:
  groups: [asking]
  when: { tools: [get_release_run_inputs, get_release_input_options, list_user_presets], codes: [] }
  level: text
  source: "build/1-content.md:13, build/5-run-it.md:15, goals/run-a-strategy.md:23-27"
---
## Do
- Ask the user only for values that are missing, in plain words.
- Save and fill those values yourself once you have them.
## Don't
- Ask for anything you can read with a tool.
## Why
- Asking for what you could look up wastes the user's time and invites wrong answers.
