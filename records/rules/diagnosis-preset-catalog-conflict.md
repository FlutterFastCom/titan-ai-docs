---
id: rules/diagnosis-preset-catalog-conflict
kind: rule
title: "On preset_catalog_conflict, re-read the composition and reconcile"
summary: "Read for: preset_catalog_conflict, prompt preset conflict, preset changed, save preset failed"
rule:
  groups: [diagnosis, build]
  when: { tools: [list_prompt_part_presets, get_prompt_part_preset, create_prompt_part_preset_version], codes: [preset_catalog_conflict] }
  level: text
  source: "build/2-ai-steps.md:63, tools/recovery.md:27"
---
## Do
- Re-read the composition with list_prompt_part_presets and get_prompt_part_preset, then reconcile your change with it.
## Don't
- Overwrite the preset blindly.
- Assert a cause you have not read, or touch other objects to make it pass.
## Why
- The preset's catalog changed under you; a blind overwrite drops someone's newer parts.
