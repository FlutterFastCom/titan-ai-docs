---
id: rules/build-prove-success
kind: rule
title: "Prove success from something only success shows"
summary: "Read for: success criteria, postcheck, verify step, prove result"
rule:
  groups: [build]
  when: { tools: [create_prompt_part], codes: [] }
  level: text
  source: "build/2-ai-steps.md:57, build/2-ai-steps.md:58"
---
## Do
- Prove success from something only success shows, such as the account's own profile page.
## Don't
- Ask the AI to verify by doing the action again.
## Why
- A feed a guest also sees proves nothing, and repeating the action can post or change things twice.
