---
id: build/4-make-it-live
kind: workflow
title: "Step 4 — make the saved steps live"
summary: "Read for: publish, release, make it live, share strategy, make public"
tools: ["update_strategy_metadata", "get_strategy_overview", "add_strategy_media", "set_strategy_cover", "create_release",  "list_releases", "get_release", "set_reusable", "add_shares", "remove_shares", "list_shares", "publish_strategy", "unpublish_strategy", "set_release_readable", "withdraw_strategy_release", "restore_strategy_release", "get_strategy_stats"]
codes: ["strategy_presentation_incomplete", "strategy_tool_set_recapture_required", "invalid_share_recipients", "share_recipient_not_found", "strategy_release_unproven", "strategy_public_text_private_data", "strategy_public_text_not_english"]
---
# Step 4 — make the saved steps live

Saving does not make anything runnable. A **release** seals one exact saved version.

## Before the release: fill every field of the strategy page (never leave one empty)
A strategy you create is not finished while its page shows an empty field. Fill all of these yourself with
`update_strategy_metadata({path:{strategy_id}, body:{…}})` (or already in `create_strategy`), from the steps you built.
Write every strategy text in English only, even when the user writes Russian (answer the user in their language; the
app shows Russian users its own interface in Russian). Never write Russian copies.
- `name` — the title, at most 60 characters, as `<App or iPhone> — <what it does>`, plus a condition only when it changes the result:
  "TikTok — Install from the App Store", "iPhone — Reset network settings", "Instagram — Publish a Reel from
  Photos, signed in". Never put the control mode or test words in it: no "(HID)", "WDA", "test", "copy", "v2",
  step numbers or "S1 block:" — Titan shows what the phone needs from the steps. Two strategies with the same result
  may differ in the condition, never in a mode word.
- `description` — one or two plain sentences, at most 160 characters: where it starts, what it delivers, what the user sees after ("Starts on the
  home screen with TikTok signed in; posts the chosen video privately; the post shows under the lock tab"). Use the
  words a user would search with (post, upload, VPN, install). This sentence and the name are what search reads to
  find the strategy by meaning.
- `fullDescription` — `{"en": …}`, Markdown, with these `##` sections in this order: "What it does" (short bullets,
  one per stage of the run), "Start state", "Inputs", "What it changes on the phone", "How long", "When it fails". No raw HTML, no live facts (counts, dates, prices).
- `estimatedMinutes` — your estimate of one run in whole minutes (1–1440), from the steps, loops and waits.
- `recommendedModels` (optional, up to 5) — `{provider, model, effort?}` of models that really ran it well: take them
  from `get_strategy_stats` with `by: "model"` (passed runs), never from a guess. An empty list clears it.

Then read the strategy back with `get_strategy_overview` and check every field above is filled. Do not
release while one is empty: fill it first. Titan refuses such a release with `strategy_presentation_incomplete`; its `error.issues`
name the empty fields — fill exactly those and send the same release again. The phone-changes notice and the run requirements (iPhone, account, other
data) are computed by Titan from the steps; you do not write them.

## The picture: a screenshot of its own passing run (the user approves which)
After a test run passed, offer the user a screenshot of that run that shows the result. On their yes:
1. `add_strategy_media({path:{strategy_id}, body:{source:{kind:"runScreenshot", chatId, messageId}}})` → `mediaId`
   (the chat and message of that run's step, from `list_user_run_steps`). Never one that shows private data (real
   accounts, names, phone numbers, codes): the picture is visible to everyone a strategy reaches and is copied into
   clones.
2. `set_strategy_cover({path:{strategy_id}, body:{mediaId}})`.
The release reply's `presentation` (`get_release`) says what the page still lacks; it is information only.

## Release
1. Release every called sub-strategy first (each exact called version needs its own live release).
2. `create_release({path:{strategy_id}, body:{strategyVersionId:<versionId from the save>, outcomeClaims:[…]}})` →
   `releaseId`. `outcomeClaims` = what a run of this release changes, in tag clauses (`build/8-enter-the-library`);
   without them the release can never enter the recommended library.
3. Tag it now: run page `build/tag-a-strategy` (you do this after every release, without asking).
4. If other strategies should be able to call this one: `set_reusable({path:{strategy_id}, body:{releaseId, reusable:true}})`.

Release refused? A dependency is missing, archived, withdrawn, not reusable, or no longer yours. Fix that exact
dependency; never point at "the latest" instead.

## Share or publish (offer it after a passing test; act on a yes)
After a test run nobody helped passed, offer once: "Everyone on Titan can run it, call it from their strategies and
see its steps — OK, or less?" Levels: run only (`publish_strategy` with `readable:false`) · + see the steps (`readable:true`) · + call
(`set_reusable`). Default is all three. Never offer it before such a test. A new strategy's release that has no such run is
refused (`strategy_release_unproven`): run it once untouched, then try again. Publishing or making steps readable also refuses an email, a phone number
or a long digit string in the public text (`strategy_public_text_private_data`: remove it), and warns on Cyrillic
outside quotes (`strategy_public_text_not_english`: write it in English, quote on-screen words).
- Share with people: `add_shares({path:{strategy_id}, body:{userIds:[...]}})` (up to 100). They can run every live
  release; they see the steps and AI instructions only of a release you made readable (`set_release_readable`, READ). Undo: `remove_shares`.
- Public for everyone: `publish_strategy`, always with `readable` true or false (`goals/share-a-strategy`). Undo: `unpublish_strategy`.
- Withdraw one bad release so nobody can start it anymore: `withdraw_strategy_release` (undo: `restore_strategy_release`).
Say it plainly first: "Everyone on Titan will be able to run it and read its steps. Or run-only, with the steps hidden?"
