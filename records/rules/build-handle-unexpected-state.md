---
id: rules/build-handle-unexpected-state
kind: rule
title: "Say what to do in an unexpected app state"
summary: "Read for: popup in step, old editor, unexpected screen, known screen"
rule:
  groups: [build]
  when: { tools: [create_prompt_part], codes: [] }
  level: text
  source: "build/2-ai-steps.md:56"
---
## Do
- Say in the step what to do if the app is in an unexpected state, such as an old editor or a popup.
- Start the step from a known screen.
## Why
- Leftover screens from earlier runs are a common cause of failed steps.
