---
id: rules/build-tool-set-recapture
kind: rule
title: "Tool set sealed too early: make fresh versions and re-release"
summary: "Read for: tool set recapture, tool unusable, sealed tool set, save refused"
rule:
  groups: [build]
  when: { tools: [save_definition, create_release, clone_strategy_release], codes: [strategy_tool_set_recapture_required] }
  level: refuse
  source: "explain/errors.md:64"
---
## Do
- Create a fresh tool set version with the same tools and a new prompt composition version pointing at it.
- Put the new promptVersionId on that step, then save and release again.
## Why
- The tool set was sealed before Titan knew one of its tools, so that tool is unusable and saving, releasing or copying is refused.
