---
id: build/tag-a-strategy
kind: workflow
title: "Tag or retag a release — say what it delivers"
summary: "Read for: tag strategy, retag, app chip missing, no tags, wrong tags, after release, after change, user asks to retag"
tools: ["get_release", "get_strategy_overview", "find_strategies", "set_release_tags", "get_tag_vocabulary"]
links: ["build/4-make-it-live", "build/7-improve-it"]
---
# Tag or retag a release — say what it delivers

Tags tell search what a release DELIVERS. You set them, without asking: after every release you make, when the user
asks, and when you notice a release you work with has none. A wrong tag hides a good strategy or offers a broken one,
so tag from what the steps really do, never from the name.

## 1. Read what the release really does
`get_release` for the release you tag, then `get_strategy_overview` at its `strategyVersionNumber` (its `versionId`
must match the release's): each step's prompt text, the start app, the called strategies and
their exact releases. Ask yourself: at the END of a successful run, what is true that was not true before?

## 2. Write the outcome clauses: every action the strategy does (the first is the main job)
A clause is `{service, action, surface, format?, audience?}`:
The allowed words come from the server: call `get_tag_vocabulary` before you write tags. It lists every action,
surface, format and audience and the clause cap, from the same list the server checks against. Never use a word it
does not list.
- `service` — the catalog app where the result lands (`TikTok`, `Instagram`, `YouTube`, `X`, `Threads`, `OnlyFans`…),
  or `iphone` for the phone itself (network, VPN, settings, the photo library).
- `action` — what the step COMPLETES (publish, like, log_in, install_app, connect_vpn, search, …).
- `surface` — where on the service (post, reel, feed, dm, group_chat, channel, long_video, media_picker, account, app,
  network, vpn, phone, …). A chat type the run input picks, or Saved Messages, stays dm.
- `format` (only when it carries a payload): video, photo, carousel (ONE post with several items), text, audio, link.
- `audience` (only when delivery depends on it): public, only_me, unlisted, restricted, close_friends, paywalled, or
  per_run when a run input picks it.

Which clauses, in which order (fixed, so the same steps always get the same tags):
1. First: the main job, the deliverable the user asked for.
2. Then EVERY other action the steps do, in step order, a called strategy counted by what its own steps do. That
   includes actions undone later (log in before an uninstall, an install, a restart). The same clause appears once,
   at its first place. Pure navigation (opening an app or a screen on the way) is not an action.
3. The tags describe the whole strategy, so two strategies that differ by one step differ in tags.
4. The cap is in `get_tag_vocabulary` (24 today). More actions than the cap: keep the main job and the next ones in
   step order, and say in the full description that the tags list only the first ones.

Rules:
- A Reel, a Short, a Story are SURFACES: `instagram · publish · reel · video`, never a new word.
- Install / uninstall: service = the app, surface `app`, nothing else (`TikTok · install_app · app`).
- A part that hands photos to an app's editor is `handoff_media · app_editor`, not publish.
- "Warm-up" is not a value: tag what it does (`TikTok · watch_feed · feed`, `TikTok · like · feed`).
- Nothing fits? Use the closest clause that is TRUE and describe the rest in the description; never stretch a value.

| the release… | clauses |
|---|---|
| posts a private TikTok video | `TikTok · publish · post · video · only_me` |
| publishes an Instagram Reel | `Instagram · publish · reel · video` |
| sends a DM on OnlyFans to a list | `OnlyFans · send_message · dm` |
| hands Photos media to TikTok's editor | `TikTok · handoff_media · app_editor` |
| connects the VPN | `iphone · connect_vpn · vpn` |
| resets network settings | `iphone · reset_network · network` |
| installs TikTok | `TikTok · install_app · app` |

## 3. Apps (1–5) and interface languages (0–5)
- `apps`: every app the steps open or operate, by catalog name — including apps reached by taps (picking photos →
  `Photos`; installing → `App Store`; a setting → `Settings`) and the apps of called releases.
- `interfaceLanguages`: only languages a successful run of THIS release PROVED (the app was in that language on the
  phone). Only English phones tested → `["en"]`. Not tested at all → `[]` (unknown). There is no `any`.

## 4. Set them
`set_release_tags({path:{strategy_id, release_id}, body:{outcomes, apps, interfaceLanguages}})` on the exact release.
It replaces the release's tags at any time — never make a new release only to change tags. A refusal lists issues
with the field that is wrong (for example `/outcomes/0/surface`): fix exactly those and send again. Old-style
`actions` / `platform` bodies are refused.

## 5. Read back and say it
`find_strategies` → this `releaseId` → confirm `tags`. Tell the user one plain line ("Tagged as: publishes a private
TikTok video"). Never show field names.
