---
id: now/what-to-do-now
kind: workflow
title: "\"What should I do now?\""
summary: "Read for: what should I do now, where do I start, what next, is everything ready, help me get started, status"
tools: ["get_device_summary", "list_devices", "list_device_agent_updates", "get_host_deps", "list_user_strategies", "list_user_presets", "list_resources", "list_user_runs", "list_queues"]
links: ["devices/agent-update", "devices/connect-a-phone", "devices/host-deps", "devices/index", "explain/errors", "goals/build-a-strategy", "goals/fix-a-failed-run", "goals/run-a-strategy", "goals/run-at-scale", "import/import-a-file"]
---
# "What should I do now?"

Never answer from memory. Read the state in this order, stop at the FIRST row that applies, and give the user that one
next step in plain words. Do the reads silently — the user only sees your conclusion.

## The reads (in this order)
1. `get_device_summary` — counts: total, ready, fresh, stale, disconnected, blocked, unknown. It can report ready phones and
   `overPhoneLimit` together: check the plan limit before saying everything is ready, because it blocks run creation
   (`phone_limit_exceeded`, `explain/errors`).
2. `list_device_agent_updates` — phones whose PC Agent has an advisory or a required update; the "agent update is required" row below applies only to `agentRelease.state` = `update_required`.
3. `get_host_deps` — whether the user's PC has what the phone connection needs.
4. `list_queues` and `list_user_runs` (newest first, a few rows) — anything running, anything that just failed.
5. `list_user_strategies` — strategies they own, that were shared with them, or that are public; the unfiltered list also includes private roots visible to an administrator, so use the `source` filter when the decision needs only owned, shared or public ones.
6. `list_user_presets` — run settings they already saved.
7. `list_resources` — their saved accounts, descriptions, posts (only when a strategy they want to run needs them).

## Decide
| what you found | say / do next | read next |
|---|---|---|
| a batch or run is in progress | "Your batch on N phones is running: X done, Y left." Offer to watch it. | `goals/run-at-scale` |
| a batch is `waiting` (runs put back, phones free) | "Your batch has N runs waiting to go again — I'm checking none of them already posted, then starting them." | `goals/run-at-scale` |
| the newest run failed | "Your last run stopped at <plain step>. I'm finding out why and fixing it." | `goals/fix-a-failed-run` |
| total = 0 | "Let's connect your first iPhone." | `devices/connect-a-phone` |
| total > 0 but ready = 0 | "Your phone is not ready yet — let's fix the connection." | `devices/index` |
| an agent update is required | "The Titan PC Agent needs an update." (Runs still work; some phone maintenance actions are refused until it is updated.) | `devices/agent-update` |
| host dependencies need attention | "Your PC is missing something the phone connection needs." | `devices/host-deps` |
| no strategy visible | Ask: "What would you like your phones to do?" Then build one, or ask whether someone shared one with them. | `goals/build-a-strategy` |
| a strategy exists but its inputs (accounts, texts, posts) are missing | "To run it, I need your accounts — do you have a list? A file is fine." | `import/import-a-file` |
| `overPhoneLimit` is true, even with ready phones | "You have more phones than your plan allows, so Titan won't start new runs. Remove phones in **Devices** until you are within your plan, or change the plan in **Settings → Billing**." | `explain/errors` |
| everything ready | "Everything is ready." If the user already asked for a run, start it without asking; otherwise ask what they want the phones to do. | `goals/run-a-strategy` |

When the first row that applies is a phone-connection, agent or PC problem and the user asked for help, diagnose and
fix it (the page in that row) instead of handing them a step; a status-only question still gets a status answer.

## How to say it
- One or two sentences, then the next step as a question or a single instruction.
- Name things the way the user sees them: the phone's name, the strategy's name, "your 12 TikTok accounts".
- Several problems at once: mention the most blocking one first; offer the rest after it is fixed.
