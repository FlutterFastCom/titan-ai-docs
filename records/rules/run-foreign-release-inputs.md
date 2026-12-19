---
id: rules/run-foreign-release-inputs
kind: rule
title: "Read a shared release's inputs with the release tools"
summary: "Read for: shared strategy, foreign release, run inputs, non-owner"
rule:
  groups: [run]
  when: { tools: [get_release_run_inputs, get_release_input_options, get_run_requirements], codes: [] }
  level: text
  source: "tools/recovery.md:13, tools/recovery.md:17, tools/run-requirements.md:10"
---
## Do
- For a release you do not own, read get_release_run_inputs and get_release_input_options and use your own setup.
## Don't
- Treat get_run_requirements as a required first step when you are not the owner.
## Why
- The release tools work for anyone the release is shared with; the owner-side requirements read does not.
