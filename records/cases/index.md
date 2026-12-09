---
id: cases/index
kind: reference
title: "Find the fix for what you see"
summary: "Read for: phone or pc problem, error code, state value, what does this status mean, how to fix"
links: ["cases/agent-connection", "cases/agent-install-and-update", "cases/host-deps", "cases/pc-and-ai-client", "cases/phone-readiness", "cases/phone-readiness-more", "cases/tunnel", "cases/usb-and-trust", "cases/wda", "devices/fix-on-the-pc", "devices/index", "devices/never-do"]
---
# Find the fix for what you see

Read this page first when a tool shows a state, a code or a symptom you can read. Find the row for what you see, open that one page, find the card whose Signal matches, and apply it. The PC Agent fixes most problems itself; a card is for when it did not.

## Where to look
| You see | Read |
|---|---|
| a phone's tunnel not ready or failed, the tunneld row, a failed `tunneld_` check, `tunnel_start_failed`, `tunnel_proof_failed`, a restart or start suggestion for tunneld, screenshots that hang | `cases/tunnel` |
| the agent offline, unpaired or not responding, a phone's trust, a stale or missing report, a source down, an over-limit account | `cases/agent-connection` |
| a newer agent version offered, an update that failed, an installer that stopped | `cases/agent-install-and-update` |
| two agents running, a stale state file, screenshots unavailable from a left-over process, or your own commands refused by your AI client | `cases/pc-and-ai-client` |
| a phone not on USB or only charging, the Apple USB service or usbmux row, a phone dropping out when the PC is busy | `cases/usb-and-trust` |
| a phone's automation link (`wda`) not ready, no build assigned, a missing or expired build download, black screenshots, a failed WDA call | `cases/wda` |
| a row of `get_host_deps` missing or undetermined, the screenshot service, a refused `host_deps_action`, the host summary | `cases/host-deps` |
| a phone's readiness, lifecycle, developer disk, screen, supervision, issue code, guidance, provisioning check or app | `cases/phone-readiness` |
| a phone's probe states, readiness report, blocked check, a screen that cannot be read, or a refused phone action | `cases/phone-readiness-more` |
| anything else | `devices/index` |

## How a card reads
Each page opens with a table "Signals on this page": one row per value, saying what it means and which card or page to use. A healthy value points to nothing. A card has five lines:
- Signal: the exact values you can read; match it before you act.
- Seen on: the system, and the agent versions when bounded.
- Cause: why it happens.
- You fix it: numbered steps, each one typed tool call or one rule of `devices/fix-on-the-pc`. After each step read the state again.
- Ask a person when: the exact condition, and who: the user on the phone, or their manager. Only then ask.

A step that needs a password, a touch on the phone or a person at Titan is never in "You fix it". Nothing here overrides `devices/never-do`.
