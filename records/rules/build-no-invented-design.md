---
id: rules/build-no-invented-design
kind: rule
title: "Build from a recipe; never invent a design"
summary: "Read for: no recipe fits, new design, invent strategy, closest recipe"
rule:
  groups: [build]
  when: { tools: [create_strategy], codes: [] }
  level: text
  source: "assistant/how-to-work.md:68, recipes/index.md:31-32"
---
## Do
- Pick the closest design from recipes/index.
- When none fits, tell the builder what is closest and what would differ, and test on one phone before anything else.
## Don't
- Invent a strategy design that recipes/index does not cover.
## Why
- Recipes record what actually ran green on real iPhones; an invented design has no evidence behind it.
