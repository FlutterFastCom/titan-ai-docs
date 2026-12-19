---
id: rules/diagnosis-text-invalid-output
kind: rule
title: "Text generation gave invalid output: run once more, then switch"
summary: "Read for: text_generate_invalid_output, bad AI text, AI output invalid"
rule:
  groups: [diagnosis, models]
  when: { tools: [create_run, list_adapters], codes: [text_generate_invalid_output] }
  level: text
  source: "explain/codes-run-text-media.md:22"
---
## Do
- Run again once.
- If it repeats, try another AI service.
## Why
- One bad reply is often random; the same failure twice points at the model or service.
