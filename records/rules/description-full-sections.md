---
id: rules/description-full-sections
kind: rule
title: "Full description: three Markdown sections in order"
summary: "Read for: full description, How it works, What changes on the phone, Before you start"
rule:
  groups: [description, presentation]
  when: { tools: [update_strategy_metadata], codes: [] }
  level: text
  source: "build/4-make-it-live.md:27"
---
## Do
- Write fullDescription as {'en'} Markdown with the sections 'How it works', 'What changes on the phone' and 'Before you start', in that order.
## Don't
- Use raw HTML, or write live facts such as counts, dates or prices.
## Why
- A fixed layout reads the same on every strategy, and live facts go stale as soon as they are saved.
