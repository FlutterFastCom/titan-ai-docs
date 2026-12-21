---
id: build/3-steps
kind: workflow
title: "Step 3 — create the strategy and save its steps"
summary: "Read for: strategy steps, save strategy, loop, repeat, sub-strategy, call another strategy"
tools: ["create_strategy", "get_definition", "save_definition", "get_strategy_overview"]
codes: ["strategy_inline_steps_unavailable", "strategy_create_steps_inline_only", "strategy_result_check_required", "strategy_version_conflict", "invalid_strategy_definition", "invalid_strategy_input", "preset_version_not_found", "strategy_dependency_not_found", "strategy_not_reusable", "strategy_plan_invalid", "strategy_step_copied", "strategy_step_near_copy", "strategy_boost_tool_refused", "payload_too_large"]
---
# Step 3 — create the strategy and save its steps

**The usual way: one call.** `create_strategy({body:{name, description, plan, planCode, definition}})` creates the
strategy with its steps, or nothing. Write each AI step inline (`kind:"ai"`, below): Titan creates its texts, its tool
set and its result check itself. Name 1–200 characters, description up to 2,000. `plan` and `planCode` come from
`check_plan` (`reference/plan-schema`): one root step per plan part, in order; an AI step's `doneWhen` is its part's
`doneWhen` word for word.

To change steps later: `get_definition` → note `versionId`, then `save_definition({path:{strategy_id},
body:{expectedVersionId, definition, plan, planCode}})`, always the WHOLE tree (`plan` and `planCode` when steps are
added, removed or moved).

## The tree — only three step kinds
```
root:  {kind:"group", name, arguments?, resourceBindings?, steps:[...]}
group: {kind:"group", name, defaultLoop?, steps:[...]}
ai:    {kind:"ai", name, whatItDoes, instructions, doneWhen, mustAvoid?, resultCheck?, bindings, autoRetries?, retryBackoffMs?, irreversible?}
llm:   {kind:"llm", name, defaultLoop?, promptVersionId, bindings, autoRetries, retryBackoffMs, irreversible, emailOtp?}
call:  {kind:"call", name, defaultLoop?, strategyId, strategyVersionId, bindings}
```
- `ai` (use this): `whatItDoes` one line a person reads (≤ 300 characters); `instructions` the task for the phone AI;
  `doneWhen` what is visible on screen when the step is done; `mustAvoid` what it must never do. The result check is on
  by default and the last AI step may not turn it off. The phone AI drives the phone by screenshot and percent taps
  with the base tools. `strategy_inline_steps_unavailable` (503): build the step the long way (`build/2-ai-steps`, then
  an `llm` step in a later save).
- `llm` pins a step you built the long way, or reuses an existing composition; never in a `create_strategy` definition.
- `expectedVersionId`: null only the first time; afterwards the exact current `versionId` from `get_definition`.
- Omit `key` on new steps. Keep a returned `key` only when the step stays under the same parent.
- `bindings` maps a step's inputs to a literal or `{inherit:"<parent argument>"}`.
- Root `arguments`: name → `text` | `number` | `boolean`.
- `resourceBindings` (root only) maps a slot to saved content:
  `{<slot>:{typeId, schemaVersion, fields:[{argument, section:"data"|"secrets"|"state", path:[...]}], toolSelectors?}}`
  (`toolSelectors`: `otpAccount`, `publishPost`). This is how "which account" or "which post" becomes a run setting.
- `call` runs an exact saved version of another strategy; it must be released before this one can be.
- Login codes: an `llm` step can carry `emailOtp:{binding, path, ruleRef:{rowId, revision}}` pointing at a saved rule.

## Repeat, retry, wait
| need | use | limits |
|---|---|---|
| repeat a step or group | `defaultLoop:{times, delayMs?, maxDurationMs?}` | times 1–1000; delay fixed ms or `[min,max]` up to 1 day; duration up to 7 days |
| repeat the whole strategy | the loop in the run settings plan (not on the root) | |
| retry a flaky AI step | `autoRetries` 0–10 with `retryBackoffMs` (≤10 entries, each ≤1 h) | never on a step marked `irreversible` |
| an action that must not run twice (posting, reset confirm) | `irreversible:true` | the executor refuses to retry it |
| wait inside a step | the phone `wait` tool, 10 s per call | ask for several waits for longer pauses |

A loop counts as done when at least one pass succeeded — check every pass before telling the user "all N worked".

## Refusals
`strategy_version_conflict` → re-read, merge, save again · `invalid_strategy_definition` / `invalid_strategy_input` →
fix what the issue points at · `preset_version_not_found` / `strategy_dependency_not_found` → a pin is wrong or not
yours · `strategy_not_reusable` → the called strategy's owner must allow reuse · `strategy_step_copied` → a step
copies another strategy's step (the error names it): replace it with a `call` step pinned to that strategy and
version; if you can read but not call it, write the step your own way · `strategy_step_near_copy` (a warning) → a step is
almost a copy of another strategy's step: call that strategy instead, unless your step really does something else ·
`strategy_boost_tool_refused` → a step of a new strategy uses a tool outside the base set: rebuild it with base tools
(`build/2-ai-steps`) · `payload_too_large` → simplify.
Limits: 500 steps, 256 pinned versions, nesting depth 8 (combined 16), 1 MiB.
