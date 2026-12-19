---
id: rules/run-new-settings-new-release
kind: rule
title: "New release needs new run settings"
summary: "Read for: new release, run settings, preset, old settings"
rule:
  groups: [run, build]
  when: { tools: [put_preset_inputs, create_strategy_preset, archive_strategy_preset], codes: [] }
  level: text
  source: "build/7-improve-it.md:18"
---
## Do
- Create new run settings from the new release.
- Archive the old run settings if they are no longer wanted.
## Don't
- Expect put_preset_inputs to move run settings to a new release.
## Why
- Run settings are pinned to one release; editing their inputs keeps running the old steps.
