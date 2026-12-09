---
id: build/4-make-it-live
kind: workflow
title: "Step 4 — make the saved steps live"
summary: "Read for: publish, release, make it live, share strategy, make public"
tools: ["create_release", "list_releases", "get_release", "set_reusable", "add_shares", "remove_shares", "list_shares", "publish_strategy", "unpublish_strategy", "withdraw_strategy_release", "restore_strategy_release"]
codes: ["invalid_share_recipients", "share_recipient_not_found"]
---
# Step 4 — make the saved steps live

Saving does not make anything runnable. A **release** seals one exact saved version.

1. Release every called sub-strategy first (each exact called version needs its own live release).
2. `create_release({path:{strategy_id}, body:{strategyVersionId:<versionId from the save>}})` → `releaseId`.
3. If other strategies should be able to call this one: `set_reusable({path:{strategy_id}, body:{releaseId, reusable:true}})`.

Release refused? A dependency is missing, archived, withdrawn, not reusable, or no longer yours. Fix that exact
dependency; never point at "the latest" instead.

## Share or publish (only when the user asks — confirm first)
- Share with people: `add_shares({path:{strategy_id}, body:{userIds:[...]}})` (up to 100). They can run every live
  release; they see the steps and AI instructions only of a release you made readable (`set_release_readable`, READ). Undo: `remove_shares`.
- Public for everyone: `publish_strategy`. Undo: `unpublish_strategy`.
- Withdraw one bad release so nobody can start it anymore: `withdraw_strategy_release` (undo: `restore_strategy_release`).
Say it plainly first: "This makes it available to everyone on Titan. Go ahead?"
