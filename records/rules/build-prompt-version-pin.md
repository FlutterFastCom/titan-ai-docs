---
id: rules/build-prompt-version-pin
kind: rule
title: "Put the composition version on the step promptVersionId"
summary: "Read for: promptVersionId, prompt composition, llm step, prompt version"
rule:
  groups: [build]
  when: { tools: [create_prompt_part_preset, save_definition], codes: [] }
  level: text
  source: "build/2-ai-steps.md:63, tools/recovery.md:25"
---
## Do
- Put exactly the composition's returned current version ID in the llm step promptVersionId.
## Don't
- Use a prompt-part version ID there.
- Guess the ID from an integer or substitute the latest after a refusal.
## Why
- Only the composition version ties instructions and tools together; pins never move by themselves.
