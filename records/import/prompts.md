---
id: import/prompts
kind: workflow
title: "Import the user's own AI prompts"
summary: "Read for: import prompts, my prompt, ai prompt text, prompt list"
tools: ["list_resource_types", "get_resource_type", "write_resources"]
links: ["build/2-ai-steps"]
---
# Import the user's own AI prompts

Type `user_prompt`: `data.name` (up to 100 characters), `data.prompt` (up to 10,000 characters), `data.maxLength`
(integer 1–2,000 — the longest answer the prompt should produce; ask if the file has none, suggest 300), optional
`data.language`. `secrets:{}`.

These are prompts a strategy can use as an input (for example to generate captions). They are not the strategy's own
step instructions — those are built with `build/2-ai-steps`.
