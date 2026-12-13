---
id: build/tag-a-strategy
kind: workflow
title: "Tag a strategy — you do it every time you touch one"
summary: "Read for: tag strategy, retag, app chip missing, no tags, strategy has no app, after release, after change"
tools: ["get_strategy_overview", "find_strategies", "set_release_tags"]
links: ["build/4-make-it-live", "build/7-improve-it"]
---
# Tag a strategy — you do it every time you touch one

Tags (apps, actions, platform, interface languages) are how the Strategies page shows the app chip and how
`find_strategies` filters. Nobody else sets them: you do, without asking, and you never leave a strategy you touched
untagged or wrongly tagged.

## When — stop and run this page
- **You created a strategy**: right after its first `create_release`.
- **You changed a strategy**: right after every new `create_release` (a fix, a new step, a new app, a new tool).
  A new release copies the tags of the previous release; they may no longer fit what the steps now do.
- **The user asks** to tag or re-tag a strategy, or says its app chip is missing or wrong.
- **You notice** a strategy you are working with has no tags (`find_strategies` shows `tags: null`).
Do it for every called sub-strategy you released too.

## 1. Read what the strategy really does
`get_strategy_overview({path:{strategy_id}})`: the steps, each step's prompt text, the start app (`startState`) and the
called strategies. Judge from the steps, not from the name.

## 2. Work out the four values
- `apps` (1–5): every app the steps open, check, install, remove or post into, by its Titan catalog name
  (for example `TikTok`, `Instagram`, `ExpressVPN`, `Settings`, `Photos`), including the apps of called strategies.
- `actions` (1–4), what the user gets, from: `post_video`, `post_photo`, `post_story`, `log_in`, `sign_up`,
  `warm_up`, `engage`, `edit_profile`, `check_account`, `read_code`, `set_up_network`, `other`.
  Examples: an upload that also sets the bio → `edit_profile`, `post_photo`, `post_video`; a login → `log_in`;
  a VPN connect or network reset → `set_up_network`; sign-out, install or cleanup → `other`.
- `platform`: the one app where the result lands (the social app it posts to or logs into), else `other`, or `none`
  for a phone-only strategy (Settings, Photos).
- `interfaceLanguages` (1–5): the app languages the steps rely on. Steps that name English buttons only → `["en"]`;
  English and Russian buttons → `["en", "ru"]`; steps that never depend on screen words → `["any"]`.

## 3. Compare with what it has now
`find_strategies({query:{q:"<the strategy's name>"}})` → the item with this `strategyId` → its `releaseId` and `tags`.
- Same as yours → done.
- `tags: null`, copied tags that no longer fit, or the user asked → step 4.

## 4. Set them
`set_release_tags({path:{strategy_id, release_id}, body:{apps, actions, platform, interfaceLanguages}})` on the
current `releaseId`. A refusal names the field and the values it expects: fix that field and send again.
Tags copied from the previous release can be replaced once by your call. Tags already set by a call on this
release cannot be changed: never make a new release only to change tags. Tell the user plainly that the tags will be
corrected with the strategy's next real change, and set them right on that release.

## 5. Check and say it
Read `find_strategies` again and confirm the new `tags`. Tell the user one plain line, for example
"Tagged it as Instagram · posting photos and videos." Never show the field names.
