---
id: import/descriptions
kind: workflow
title: "Import descriptions (captions, bios, any short texts)"
summary: "Read for: import descriptions, captions, bios, texts, list of texts"
tools: ["list_resource_types", "get_resource_type", "write_resources"]
---
# Import descriptions (captions, bios, any short texts)

The description type has one field: `data.value`, 1–10,000 characters, `secrets:{}`. Find its type with
`list_resource_types` (the built-in type whose schema is just `value`).

- One row / line / paragraph = one description. Ask once if the split is unclear: "Is each line a separate caption?"
- Save the text in English: translate text in another language into English first and tell the user once that Titan
  keeps everything in English (`assistant/how-to-work`, Language). Keep emojis, hashtags and line breaks as written.
- Skip empty rows; trim spaces at the ends only.
- Duplicates are allowed — mention them, don't drop them silently.
