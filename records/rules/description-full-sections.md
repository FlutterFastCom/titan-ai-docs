---
id: rules/description-full-sections
kind: rule
title: "Full description: six Markdown sections in order"
summary: "Read for: full description, sections, What it does, Start state, Inputs, When it fails"
rule:
  groups: [description, presentation]
  when: { tools: [update_strategy_metadata], codes: [] }
  check: { kind: requiredHeadings, field: fullDescription, headings: ["What it does", "Start state", "Inputs", "What it changes on the phone", "How long", "When it fails"] }
  level: text
  source: "build/4-make-it-live.md:27"
---
## Do
- Write fullDescription as {'en'} Markdown with these ## sections, in order: What it does, Start state, Inputs, What it changes on the phone, How long, When it fails.
## Don't
- Use raw HTML, or write live facts such as counts, dates or prices.
## Why
- A fixed layout reads the same on every strategy, and live facts go stale as soon as they are saved.
