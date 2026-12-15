---
id: build/tag-a-strategy
kind: workflow
title: "Tag or retag a release — say what it delivers"
summary: "Read for: tag strategy, retag, app chip missing, no tags, wrong tags, after release, after change, user asks to retag"
tools: ["get_strategy_overview", "find_strategies", "set_release_tags"]
links: ["build/4-make-it-live", "build/7-improve-it"]
---
# Tag or retag a release — say what it delivers

Tags tell search what a release DELIVERS. You set them, without asking: after every release you make, when the user
asks, and when you notice a release you work with has none. A wrong tag hides a good strategy or offers a broken one,
so tag from what the steps really do, never from the name.

## 1. Read what the release really does
`get_strategy_overview({path:{strategy_id}})`: each step's prompt text, the start app, the called strategies and
their exact releases. Ask yourself: at the END of a successful run, what is true that was not true before?

## 2. Write 1–4 outcome clauses (the first is the main job)
A clause is `{service, action, surface, format?, audience?}`:
- `service` — the catalog app where the result lands (`TikTok`, `Instagram`, `YouTube`, `X`, `Threads`, `OnlyFans`…),
  or `iphone` for the phone itself (network, VPN, settings, the photo library).
- `action` — what it COMPLETES: publish, schedule, delete_post · watch_feed, like, comment, reply,
  moderate_comment, follow, unfollow, repost, quote_repost, send_message, save_bookmark, add_to_collection ·
  read_stats, read_inbox · sign_up, log_in, log_out, clear_saved_login, retrieve_code, enter_code, edit_profile,
  set_privacy, switch_account, list_accounts, check_account, recover_account, delete_account · install_app,
  uninstall_app, update_app, open_screen · import_media, handoff_media, select_media, edit_media, delete_media ·
  connect_vpn, disconnect_vpn, reset_network, toggle_airplane, check_network, restart_phone, set_setting.
- `surface` — where on the service: post, reel, short, story, highlight, live, draft, feed, comment, dm, profile,
  account, account_status, analytics, shop, app, app_editor, photos_library, network, vpn, proxy, language,
  photo_sync, verification.
- `format` (only when it carries a payload): video, photo, carousel (ONE post with several items), text, audio, link.
- `audience` (only when delivery depends on it): public, only_me, unlisted, restricted, close_friends, paywalled.

Which clauses, in which order (fixed, so the same steps always get the same tags):
1. First: the main job, the deliverable the user asked for.
2. Then only what is still true when the run ends: the net change from start to end. Something done and undone later
   is not a clause (a login wiped by an uninstall, an install followed by an uninstall). A restart is never a clause
   unless it IS the job.
3. Order after the first, fixed: account state (signed in or out at the end, profile edited, privacy set) → phone
   state (network reset, VPN, airplane, setting) → app presence (installed or removed at the end) → media added or
   removed.
4. More than 4 → keep the first 4 in that order. Fewer is fine: never pad.

Rules:
- The action is the result at the end. Logging in halfway through a posting job is not this release's action —
  unless the release promises and checks the signed-in state too.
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
