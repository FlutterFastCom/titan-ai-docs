---
id: rules/tags-apps-languages
kind: rule
title: "List every app used and only proven interface languages"
summary: "Read for: apps tag, interface languages, tag languages, which apps"
rule:
  groups: [tags]
  when: { tools: [set_release_tags], codes: [] }
  level: text
  source: "build/tag-a-strategy.md:59, build/tag-a-strategy.md:61"
---
## Do
- List every app the steps open or operate, including apps reached by taps (Photos, App Store, Settings) and apps of called releases.
- Set interfaceLanguages only to languages a successful run of this release proved; use [] when untested.
## Don't
- Write 'any' as an interface language.
## Why
- A language tag promises the strategy works on phones in that language; only a real run can show that.
