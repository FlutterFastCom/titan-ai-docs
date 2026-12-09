---
id: recipes/full-cycle
kind: workflow
title: "Recipe — the full cycle"
summary: "Read for: full cycle, reset vpn login post cleanup, complete automation, fresh device each time"
tools: ["create_strategy", "save_definition", "create_release"]
---
# Recipe — the full cycle   (PROVEN end to end: 2 green runs, 2026-10-24)

A parent strategy that calls, in order: clean up → network reset → VPN → (optional leak check) → install TikTok →
login → post → clean up. Each part is its own recipe; the whole chain ran green end to end twice (2026-10-24).

Before building: say you will build it and test it once on one phone, watching each step.

Build: release every child first; the parent's `call` steps pin each child's exact version. Inputs: phone, VPN
location, account (with login-code setup), post, caption, audience. The leak check only measures; it does not stop the
run or guarantee anonymity — don't present it as protection.

## Ask
"Is the network reset needed every time? Must TikTok be removed at the end? Which VPN location?"
