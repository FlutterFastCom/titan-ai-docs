---
id: rules/description-english-only
kind: rule
title: "Save every stored text in English"
summary: "Read for: saving a strategy text, resource label, captions and posts, Russian user, translate before saving"
rule:
  groups: [description, language]
  when: { tools: [write_resources, save_definition, create_strategy, update_strategy_metadata], codes: [resource_invalid_request] }
  level: refuse
  source: "assistant/how-to-work.md:38-42, import/descriptions.md:14-15, build/4-make-it-live.md:16, tools/resource-types.md:12"
---
## Do
- Save every stored text in English: strategy name and texts, resource type label and description as {'en': ...} only, captions, bios, comments, posts.
- Translate first and tell the user once; keep answering the user in their own language.
## Don't
- Write Russian copies of stored texts.
- Translate logins, emails, passwords, usernames, links, hashtags or names an app shows.
## Why
- Stored texts are shared across users and the server refuses a non-English label; logins and app names must stay exact to work.
