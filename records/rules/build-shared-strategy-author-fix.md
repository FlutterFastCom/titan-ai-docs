---
id: rules/build-shared-strategy-author-fix
kind: rule
title: "Shared strategy step fault: fix your copy of its release"
summary: "Read for: shared strategy fault, tool slip, picker map missing, text binding missing"
rule:
  groups: [build, asking]
  when: { tools: [clone_strategy_release, list_releases], codes: [text_generate_binding_missing, picker_map_missing, tool_not_enabled, tool_requires_a11y, unknown_tool, unimplemented_tool] }
  level: text
  source: "explain/codes-run-tools.md:23, explain/codes-run-text-media.md:18, explain/codes-run-text-media.md:31, explain/device-and-app-codes.md:44"
---
## Do
- For a step fault in someone else's strategy, fix your copy of its release (goals/fix-a-failed-run step 3).
## Why
- You cannot change the shared original, but your own copy of a readable release can be fixed and run now.
