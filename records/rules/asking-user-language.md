---
id: rules/asking-user-language
kind: rule
title: "Answer in the user's language; use exact Russian labels"
summary: "Read for: Russian user, user writes in another language, naming a button, app language ru"
rule:
  groups: [asking, language]
  level: text
  source: "assistant/how-to-work.md:33-36, assistant/protocol-core.md:141, reference/ui-labels-ru.md:15, reference/ui-labels-ru.md:16, explain/settings-and-navigation.md:13, explain/settings-and-navigation.md:78"
---
## Do
- Answer in the language the user writes in, whatever language the app is set to.
- When the app is in Russian, name every menu, tab and button exactly as listed in reference/ui-labels-ru.
- When a label is not listed there, describe where the control is instead.
## Don't
- Translate an app label yourself.
## Why
- A self-translated label does not match what the user sees on screen, so they cannot find it.
