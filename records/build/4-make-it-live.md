---
id: build/4-make-it-live
kind: workflow
title: "Step 4 — make the saved steps live"
summary: "Read for: publish, release, make it live, share strategy, make public"
tools: ["update_strategy_metadata", "get_strategy_overview", "add_strategy_media", "set_strategy_cover", "create_release", "set_release_tags", "list_releases", "get_release", "set_reusable", "add_shares", "remove_shares", "list_shares", "publish_strategy", "unpublish_strategy", "withdraw_strategy_release", "restore_strategy_release"]
codes: ["strategy_presentation_incomplete", "strategy_tool_set_recapture_required", "invalid_share_recipients", "share_recipient_not_found"]
---
# Step 4 — make the saved steps live

Saving does not make anything runnable. A **release** seals one exact saved version.

## Before the release: fill every field of the strategy page (never leave one empty)
A strategy you create is not finished while its page shows an empty field. Fill all of these yourself with
`update_strategy_metadata({path:{strategy_id}, body:{…}})` (or already in `create_strategy`), from the steps you built:
- `description` — the short description: one plain sentence saying what the strategy does for the user.
- `fullDescription` — `{"en": …, "ru": …}`, both languages, Markdown, with these sections in this order:
  "How it works" / "Как это работает" (short bullets, one per stage of the run), "What changes on the phone" /
  "Что изменится на телефоне", "Before you start" / "Перед запуском" (what the user must have ready: phone, account,
  posts or other data). No raw HTML, no live facts (counts, dates, prices).
- `estimatedMinutes` — your estimate of one run in whole minutes (1–1440), from the steps, loops and waits.

Then read the strategy back with `get_strategy_overview` and check every field above is filled in both languages. Do not
release while one is empty: fill it first. Titan refuses such a release with `strategy_presentation_incomplete`; its `error.issues`
name the empty fields — fill exactly those and send the same release again. The phone-changes notice and the run requirements (iPhone, account, other
data) are computed by Titan from the steps; you do not write them.

## Offer a cover image (always ask)
After the fields are filled, ask the user once: "Should I make a cover image for this strategy?" Only on yes:
1. Make a 16:9 illustration of what the strategy does: PNG, JPEG or WebP, at most 2 MiB. Never show private data
   (real accounts, names, phone numbers, codes); the cover is visible to everyone a strategy is shared with and is
   copied into clones.
2. `add_strategy_media({path:{strategy_id}, body:{kind:"upload", dataBase64:…}})` → `mediaId`.
3. `set_strategy_cover({path:{strategy_id}, body:{mediaId}})`.
If you cannot make images, say so plainly and continue without a cover.

## Release
1. Release every called sub-strategy first (each exact called version needs its own live release).
2. `create_release({path:{strategy_id}, body:{strategyVersionId:<versionId from the save>}})` → `releaseId`.
3. Tag the release right away: `set_release_tags({path:{strategy_id, release_id}, body:{apps:[…], actions:[…],
   platform:…, interfaceLanguages:[…]}})`. `apps`: up to 5 app names exactly as Titan's app catalog names them;
   `actions`: up to 4 of post_video, post_photo, post_story, log_in, sign_up, warm_up, engage, edit_profile,
   check_account, read_code, set_up_network, other; `platform`: the main app's catalog name, `other` or `none`;
   `interfaceLanguages`: up to 5 ISO 639-1 codes of the app language the steps expect, or `["any"]`. Tags are set once
   per release and never change, so check them before sending; a refusal names the field and the values it expects.
4. If other strategies should be able to call this one: `set_reusable({path:{strategy_id}, body:{releaseId, reusable:true}})`.

Release refused? A dependency is missing, archived, withdrawn, not reusable, or no longer yours. Fix that exact
dependency; never point at "the latest" instead.

## Share or publish (only when the user asks — confirm first)
- Share with people: `add_shares({path:{strategy_id}, body:{userIds:[...]}})` (up to 100). They can run every live
  release; they see the steps and AI instructions only of a release you made readable (`set_release_readable`, READ). Undo: `remove_shares`.
- Public for everyone: `publish_strategy`. Undo: `unpublish_strategy`.
- Withdraw one bad release so nobody can start it anymore: `withdraw_strategy_release` (undo: `restore_strategy_release`).
Say it plainly first: "This makes it available to everyone on Titan. Go ahead?"
