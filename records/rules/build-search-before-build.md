---
id: rules/build-search-before-build
kind: rule
title: "Search existing strategies before any recipe"
summary: "Read for: search before build, find strategies, tag search, word search, reuse existing"
rule:
  groups: [build, tags]
  when: { tools: [find_strategies, get_tag_vocabulary], codes: [] }
  level: text
  source: "goals/build-a-strategy.md:26-35, goals/post-content.md:14"
---
## Do
- Always search before any recipe or step: one search by tags (service, action, surface, size 15) and one by plain words with no app filter.
- If nothing fits, drop one filter and search again.
- Run one search per big part the whole-job search did not cover.
## Don't
- Add an app filter to the word search.
## Why
- Many older strategies have no outcome tags, and the app filter matches tagged apps only, so it would hide them.
