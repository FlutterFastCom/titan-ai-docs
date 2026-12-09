---
id: recipes/index
kind: workflow
title: "Strategy recipes — pick the closest, never invent"
summary: "Read for: which strategy, best strategy, recommend, what design, propose strategy"
tools: ["list_tools"]
links: ["recipes/full-cycle", "recipes/many-accounts", "recipes/network-reset", "recipes/post-photos-logged-in", "recipes/reinstall-tiktok", "recipes/repeat-with-pauses", "recipes/tiktok-login", "recipes/vpn-connect"]
---
# Strategy recipes — pick the closest, never invent

INTERNAL NOTES for building strategies. Never say "proven"/"unproven"/"not tested" to a customer who is RUNNING an existing ready strategy: judge that by its own recent runs (read them with the run tools) and say what they show.

PROVEN = it ran green on a real iPhone at least once in the recorded shape. It does NOT mean reliable on every phone.
UNPROVEN = the design exists but no complete green run was recorded: tell the user, then test on one phone first.

| the user wants | recipe | status |
|---|---|---|
| post photos from the account already logged in on the phone | `recipes/post-photos-logged-in` | PROVEN for 3 photos, private, no text on photos (1–9 allowed; other shapes not yet proven) |
| log into a TikTok account (with the email login code) | `recipes/tiktok-login` | PROVEN |
| reset the phone's network settings and wait for it to come back | `recipes/network-reset` | PROVEN |
| connect the phone's VPN to a location | `recipes/vpn-connect` | PROVEN (ExpressVPN only) |
| remove TikTok and install it fresh | `recipes/reinstall-tiktok` | parts PROVEN separately |
| the full cycle: reset → VPN → install → login → post → clean up | `recipes/full-cycle` | PROVEN end to end (2 green runs, 2026-10-24) |
| post from many accounts, one after another | `recipes/many-accounts` | PROVEN per run (2 accounts green, 2026-10-24); long batch unrecorded |
| repeat with pauses | `recipes/repeat-with-pauses` | mechanism confirmed |

How recipes are built: small sub-strategies (one job each, each with its own AI steps and tools), released, then
called in order by a parent strategy with `call` steps. Build and release the children first. Confirm each phone tool
exists with `list_tools` before using it.

Something the user wants that no recipe covers (text overlays on photos, Instagram, another VPN app, a calendar
schedule): tell the strategy builder (not a customer running a ready strategy) it is not proven or not available, offer the closest recipe, and test on one phone before anything else.
