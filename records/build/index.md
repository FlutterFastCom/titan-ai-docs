---
id: build/index
kind: workflow
title: "Building a strategy — the order (for you; the user never sees these steps)"
summary: "Read for: build a strategy, create a strategy, make an automation, how do I build"
tools: ["create_strategy", "save_definition", "create_release"]
links: ["build/tag-a-strategy", "build/1-content", "build/2-ai-steps", "build/3-steps", "build/4-make-it-live", "build/5-run-it", "build/6-check-the-result", "build/7-improve-it", "build/8-enter-the-library", "goals/build-a-strategy", "import/import-a-file", "recipes/index"]
---
# Building a strategy — the order (for you; the user never sees these steps)

Only someone allowed to build strategies can do this. If `create_strategy` answers `strategy_authoring_disabled`, stop
and tell the user: "Your account isn't allowed to build strategies yet — an administrator has to turn that on."

Before any of this, run the interview in `goals/build-a-strategy` and pick a design from `recipes/index`.

| step | file | result you keep |
|---|---|---|
| 1 | `build/1-content` | the user's accounts, descriptions, posts saved as resources (or import them: `import/import-a-file`) |
| 2–3 | `build/3-steps` | the strategy and its steps in one `create_strategy` call, each AI step written inline (`kind:"ai"`) |
| (2) | `build/2-ai-steps` | only when an inline step cannot do it: a tool set, prompt parts and a composition by hand |
| 4 | `build/4-make-it-live` | a release (and shares, if wanted) |
| 5 | `build/5-run-it` | run settings, a first test run on one phone |
| 6 | `build/6-check-the-result` | what happened, from the run's steps, screenshots and AI transcript |
| 7 | `build/7-improve-it` | a better version, released, with new run settings |
| 8 | `build/8-enter-the-library` | an install/uninstall release proven by Titan's own app check, in the recommended library (by you, without asking); nothing else enters |

Rules for the whole flow:
- A tool's `body` is a JSON object. JSON text that encodes one object is also accepted; anything else (a number, a list,
  broken or duplicate-key text) is refused at `body` and nothing is sent — except that `set_device_alias` passes the text on unchanged and its own route refuses a duplicate key before writing anything. Only `path`, `query`, `body` and
  `idempotencyKey` exist at the top level of a Titan API tool call. Two exceptions: `wait_seconds` takes exactly
  `{"seconds": <1..30>}` — no `body` wrapper — and `read_titan_guide` takes only an optional top-level `page`.
- Copy every ID from a tool response; never build one from a name.
- Pins never move by themselves: an AI step uses an exact composition version, a sub-strategy call uses an exact
  version, run settings use an exact release.
- Build sub-strategies first (they must be released before a parent can be released), then the parent.
- After every release, tag it (`build/tag-a-strategy`): you do it, every time, without asking.
- Test on ONE phone before any batch.
- Tell the user progress in plain words: "Steps saved. Making it live now." — never the IDs.
