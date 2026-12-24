---
id: build/2-ai-steps
kind: workflow
title: "Step 2 — the AI steps (what each step tells the phone-driving AI)"
summary: "Read for: the long way to build an AI step by hand: prompt parts, presets, tool set (inline AI steps first)"
tools: ["list_tools", "get_tool", "list_tool_sets", "get_tool_set", "create_tool_set", "get_prompt_part_lookups", "create_prompt_part", "create_prompt_part_preset", "get_prompt_part_preset", "list_prompt_part_presets"]
codes: ["preset_catalog_conflict"]
---
# Step 2 — the AI steps (what each step tells the phone-driving AI)

**The long way: only when an inline AI step cannot do the job.** Write AI steps inline in `create_strategy` /
`save_definition` (`kind:"ai"`, `build/3-steps`): Titan makes the texts, the tool set and the result check itself.
Come here only when an inline save answers `strategy_inline_steps_unavailable`, or the step needs a tool outside the base
set; never rebuild a working inline step by hand.

Every action on the phone happens inside an **AI step**: an AI looks at the screen and uses phone tools to reach the
step's goal. Each AI step needs: a **tool set** (which phone actions it may use), **prompt parts** (its instructions),
and one **prompt composition** that ties them together.

## 1. Pick the phone actions (tool set)
`list_tools` (enabled ones) → `get_tool` to read what each does. Reuse an existing tool set when one fits
(`list_tool_sets`, `get_tool_set_version`); otherwise `create_tool_set({body:{name, toolIds:[...]}})` (1–100 enabled tools,
in order) and keep the returned tool-set version ID. Useful phone tools that exist today include: launching apps,
typing text, waiting (max 10 s per call), waiting for an email login code, installing / uninstalling / checking an app,
preparing post media, reading slide overlay text, and finishing a
task. Always confirm with `list_tools` — never assume one exists.

Give a step only the tools it needs: fewer tools, fewer wrong moves.

### Base tools only
Titan supports iOS 18 and later and drives the phone with base control. Build every step of a new strategy from the
tools below and nothing else; never offer or mention WDA. A faster variant exists only when the user asks for one, and
it is built from a proven base strategy. Tools a new strategy may use (Titan's own table):
- **Base tools:** `tap_by_pct`, `swipe_by_pct`, `long_press_by_pct`, `type_text`, `scroll`, `press_button`,
  `launch_app`, `is_app_installed`, `open_url`, `select_music`,
  `apply_text_overlays`, `apply_stickers`, `terminate_app` (closes an app so it starts fresh),
  `clear_field_without_a11y` (empties the focused text field), `continuous_drag_by_pct` (press, hold and drag, for
  example to reorder slides), `open_screen` (wakes a black or locked screen in the middle of a run),
  `wait_for_device_ready`, and the phone-free ones (`wait`, `take_screenshot`, `task_complete`, `uninstall_app`,
  `mediaPack`, `email_await_otp`).
- **Never in a new strategy:** `install_app`, `connect_vpn`, `share_photos`, `share_photos_to_tiktok`, `cycle_airplane_mode`,
  `dismiss_alert`, `clear_field`, the `raw_*` tools, `reset_network_settings`.
- **Dead names:** `tap`, `fill`, `swipe`, `press_back`, `list_elements`, `analyze_screen`, `search_with_spotlight`,
  `select_newest_photos`. `list_tools` leaves them out; older tool sets still hold them, but the AI on the phone never
  gets them: a call is refused (`tool_not_enabled`). Do not put them in a tool set or in a text, and take them out when you change an old strategy.
  Going back is `tap_by_pct` on the visible back or close button, or `swipe_by_pct` from the left edge to the middle.
- **Deprecated, do not use:** `select_newest_photos_fast`, `analyze_picker_grid`, `tap_picker_circles`. They choose media
  inside TikTok's own gallery. Load the post's media with `mediaPack`, select it in the iPhone's Photos app and hand it
  to the target app through the share sheet (`recipes/post-photos-logged-in`).

What the tools on the "never" and "deprecated" lists do is done with an AI step that taps on screenshots instead (open the app, find the button, tap it, check
the result).

### Write steps that run on any phone and for anyone
- Name a control by its role and place ("the red record button at the bottom"), never only by its quoted label: the
  user's phone may show another language. Text in another script (Cyrillic) only inside quotes.
- Never write a real account, email, phone number or code into a step, title or description; it comes from an input.
- Many accounts are an account input plus a batch (`goals/run-at-scale`), never accounts written into the steps.

## 2. Write the instructions (prompt parts)
`get_prompt_part_lookups` lists the choices. Roles: `system` (who the AI is), `task` (what to achieve in this step),
`turn` (how to act each turn), `success_criteria` (what must be visibly true at the end), `postcheck` (how to double
check). `create_prompt_part({body:{name, role, body}})` creates the first version. If the text needs inputs, append a version
with `create_prompt_part_version({path:{part_id}, body:{..., argSignature:[{name, label, source:"manual", valueType, required}]}})` —
`valueType` is one of string, number, email, phone, secret, textarea. Inputs appear in text as `{{namespace.path}}`.

Writing good step instructions (from what worked on real phones):
- One clear goal per step ("Open the profile and set the bio to …"), with the exact end screen as success.
- Say what to do if the app is in an unexpected state (an old editor, a popup) — start from a known screen.
- Prove success from something only success shows (the account's own profile page, not a feed a guest also sees).
- Never ask the AI to "verify" by doing the action again.

## 3. Tie them together (prompt composition)
`create_prompt_part_preset({body:{name, initialVersion:{chatConfigAuthored:{postcheck:{enabled}, vision:{autoTrigger,
sparseThreshold}, budgets:{maxLlmTurns, maxDurationMs}}, parts:[{promptPartVersionId, orderIndex}], toolSetVersionId}}})`.
Keep its current version ID: that is the AI step's `promptVersionId`. On `preset_catalog_conflict`, re-read the
composition and reconcile — never overwrite blindly.

Every Titan API tool call takes only `path`, `query`, `body` and `idempotencyKey` at the top level; any other top-level
field is refused. Two native tools differ: `wait_seconds` takes exactly `{"seconds": <1..30>}` with no `body`, and `read_titan_guide` takes only an optional top-level `page`.
