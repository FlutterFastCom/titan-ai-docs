---
id: goals/run-at-scale
kind: workflow
title: "Run on many phones / for many accounts / repeatedly"
summary: "Read for: many phones, all accounts, batch, repeat, schedule, every day, queue, run for each account"
tools: ["preview_queue", "create_and_start_queue", "create_queue_draft", "finalize_queue_draft", "start_queue", "list_queues", "get_queue_summary", "list_queue_items", "get_queue_item", "list_queue_item_steps", "list_queue_item_inputs", "list_queue_workers", "pause_queue_worker", "requeue_queue_item", "requeue_queue_items", "resume_queue", "soft_pause_queue", "stop_queue", "move_queue_to_release"]
links: ["build/3-steps", "build/7-improve-it", "explain/codes-batch-drafts", "explain/codes-batch-live", "explain/errors", "goals/fix-a-failed-run", "goals/run-a-strategy"]
---
# Run on many phones / for many accounts / repeatedly

## Ask
- Many accounts ⇒ a batch. Say this up front, and say one single test run goes first.
- Readiness = recent runs of the strategy; never say "not proven" to the customer. Read run settings first and offer them (VPN country etc.) as defaults; skip accounts whose last login failed; VPN is a run setting, a saved proxy is never a VPN.
- "Which phones?" (default: all ready ones) · "For which accounts or posts?" · "How many in total?"

## Do
1. Run settings must exist first (`goals/run-a-strategy` steps 1–3). Test once on one phone first (a single run, then the batch).
2. Read the run settings' current version ID and pass it as `strategyPresetVersionId` to BOTH the preview and the start
   — otherwise an edit in between changes what runs. `preview_queue` with the setup, AI service, phones (`workerDeviceRowIds` = the numeric `rowId` from
   `list_devices`) and the list that drives it (one run per account/post: `mode:"driver"` with `values`; same value
   every time: `fixed`; rotate a list across runs: `cycle`). It creates nothing — read its `itemCount`. A passing
   preview reserves no phone or driver: the start can still return `run_queue_worker_in_use` or
   `run_queue_driver_in_use` for the same body (`explain/codes-batch-drafts`).
3. Once the single test run passed, say it plainly and start without asking. For a strategy that posts, that test is
   the private test of `goals/run-a-strategy` step 5 (Only me, «Только я»; comments too); no private choice in the
   strategy or the app: ask once before the first public batch. Then: "That's 24 runs across 3 phones, one per
   account — starting now."
4. `create_and_start_queue` with the same body plus `expectedItemCount` — this STARTS it. Want to prepare without
   starting? `create_queue_draft` → … → `finalize_queue_draft` → `start_queue` later.
5. Watch: `get_queue_summary` gives the whole batch in numbers (items by status, average time of a passed one); never
   page the item list to count. Phones: `list_queue_workers`. Report progress every few minutes, not every poll.
   One item: `get_queue_item` (its phone and every attempt, with result, reason and run ID), `list_queue_item_steps`
   (how far it got; a step in state `unknown`, or `stepHistory` "none", means nobody knows: never say "not started"),
   `list_queue_item_inputs` (what it was given; "hidden" is a typed value Titan does not show, not a missing one).
6. Run failed items again without asking, once you checked that a failed posting item did not already post (a requeue
   reruns the batch's own release). Failed ones first: `list_queue_items` with `view:"full"` and `sort:"attention"`
   (any `sort` needs `view:"full"`). Check EACH posting item by itself, also when you put back many: its attempts in
   `get_queue_item`, then the steps of that run. Cannot tell for one: leave it out and tell the user which one.
   One item: `requeue_queue_item`. Several: `requeue_queue_items` (up to 100), for each its `itemId`, `claimGeneration`
   as `expectedClaimGeneration` and `scheduleVersion` as `expectedScheduleVersion` (`null` stays `null`). It answers
   one result per item: read them all; sending the same request again is safe. What happens next:
   - batch still running (`active`): it stays active and the item runs again soon, by itself;
   - batch finished (`completed`): it becomes `waiting` with all its phones free and does NOT start by itself —
     `resume_queue` starts it again (no question either);
   - a `waiting` batch stays `waiting`: requeueing another item does not start its phones again;
   - a `ready` or `paused` batch keeps its status.
7. You fixed and released the strategy while its batch runs: move the rest onto the fix without asking. Make run
   settings from the new release (`build/7-improve-it` step 4), then call `move_queue_to_release` with their version
   ID: items that have not started run on the fix, running items finish on the release they started with, and items
   that passed or failed are not run again (requeue a failed one as in step 6 to run it on the fix). Watch it as in
   step 5. Someone else's strategy: move the batch onto your fixed copy (`goals/fix-a-failed-run` step 4).

## The `args` list — copy these shapes
`args` says what each run gets for each input of the strategy.
Every type is spelled out in the tool's own input schema (`QueueArgRequest`, `QueueValueRequest`).

**Where the `selector` comes from:**
- Your own strategy: `get_run_requirements` with `strategyPresetId` → `pickers[].selectorKey` (a picker) or `scalars[].name` (a typed value). Copy it exactly; a label is never a selector.
- Someone else's shared strategy: `get_release_run_inputs` → each input's `queueArgument.selector` and `queueArgument.path`; `queueArgument.canBeDriver` says whether it can drive a batch (`canBeDraftDriver` for a draft). Pickable row ids come from `get_release_input_options`.
- `path` is `[]` (or left out) for an input of the whole strategy. A saved-resource input inside a called strategy can also show `path: []`, so never judge from `path` whether an input can drive — read `canBeDriver`.

**Exactly ONE entry is the driver** (`mode: "driver"`): one run per value in its `values`. It must be an input of the whole strategy (`canBeDriver` true).
A direct batch (`preview_queue`, `create_and_start_queue`) with no driver is refused, even when every other input is filled. A progressive draft can be created without a driver (`create_empty_queue_draft`) and given one before `finalize_queue_draft`.
Check driver eligibility before the preview: use the draft workflow when only `canBeDraftDriver` is true; with neither `canBeDriver` nor `canBeDraftDriver`, use single runs (`create_run`, `play_run`).
If the strategy has a single input and it is an input of the whole strategy (`canBeDriver` true, for example only a product description), that input IS the driver: list the same text once per run you want. A single input that is a saved resource inside a called strategy has `canBeDriver` false: it can drive a draft only, never a direct batch.
Every other input of the whole strategy must be listed too, as `fixed` (same value for every run) or `cycle` (rotate through a list) — even an optional one.

**Each value** is one of:
- typed text: `{ "kind": "manual", "value": "…" }`
- a picked row of another kind of list: `{ "kind": "entity", "rowId": 123 }`. Accounts, posts, descriptions and Wi-Fi profiles are never picked this way: send them as a saved resource (next line).
- a saved resource: `{ "kind": "resource", "typeId": "…", "schemaVersion": 1, "rowId": "…" }`. Build it from two
  reads — an option alone is NOT enough: `typeId` and `schemaVersion` come from that input in
  `get_release_run_inputs` (its `typeId` / `schemaVersion`), and `rowId` comes from the chosen option of
  `get_release_input_options` (an option is only `{rowId, label}`). Never send the option's `label`.

Two runs of a strategy whose only input is a product description, across two phones:
```json
{
  "presetId": 123,
  "strategyPresetVersionId": "<your run settings' version ID>",
  "llmAdapterId": 45,
  "workerDeviceRowIds": [11, 12],
  "args": [
    { "selector": "<selector>", "path": [], "mode": "driver", "values": [
      { "value": { "kind": "manual", "value": "<product description>" } },
      { "value": { "kind": "manual", "value": "<product description>" } }
    ] }
  ],
  "expectedItemCount": 2
}
```
`preview_queue` takes the same body without `expectedItemCount`; send the `itemCount` it returns as `expectedItemCount`.
Whichever phone is free takes the next run. To pin a run to one phone, add `"assignedWorkerDeviceRowId": 11` next to that run's `value`.
`workerDeviceRowIds` must list each phone once, and a pinned `assignedWorkerDeviceRowId` must be one of them; a refusal names `/workerDeviceRowIds` or the exact item's assignment in `issues`.

One run per account, with the same caption on every run:
```json
"args": [
  { "selector": "<account selector>", "mode": "driver", "values": [
    { "value": { "kind": "resource", "typeId": "<account typeId>", "schemaVersion": 1, "rowId": "<account rowId 1>" } },
    { "value": { "kind": "resource", "typeId": "<account typeId>", "schemaVersion": 1, "rowId": "<account rowId 2>" } }
  ] },
  { "selector": "<caption selector>", "mode": "fixed", "value": { "kind": "manual", "value": "<caption>" } }
]
```

A draft (`create_queue_draft`) takes `driver.selector` instead of `args`, and its driver must be a picked row or a saved resource, never typed text.
Send only that input's `queueArgument.selector` as `driver.selector`, never a `path`. A saved resource inside a called strategy (`canBeDriver` false, `canBeDraftDriver` true) can drive a draft but not `create_and_start_queue`.
For a typed-text driver, use `create_and_start_queue`.

After a refusal, read the code in `explain/errors` and compare your body with these shapes.
Fix only what differs from them and send it once more; if it is refused again, stop and tell the user plainly what is refused — never guess further variants.

In the app the same batches live under **Work → Queues**.

## Limits to tell the user honestly
- A batch has no pause between runs and no "stop after the first failure": it keeps going until every run is done or
  you stop it. Titan itself stops the batch for good when the account has more phones than its plan allows (stop
  reason `phoneLimitExceeded`, see `explain/codes-batch-live`), and pauses it when the account's access ends. If the user needs either, say so before starting, and offer single runs one after another instead
  (with a wait between them and a check of each result).
- A batch needs one list that drives it; a strategy with no such input runs as single runs instead — never invent a
  dummy list.
- Repeats and pauses inside a run are supported (`build/3-steps`). A calendar schedule ("every day at 9:00") is NOT
  confirmed to exist — say so instead of promising it.
- Multiple accounts on one phone need a login step for each account — rotation without it posts from the same account.
