---
id: devices/control-the-phone
kind: workflow
title: "See the phone's screen and act on it"
summary: "Read for: see the phone screen, what is on the phone, tap on the phone, phone stuck, run stuck"
tools: ["get_device_screen", "device_action", "device_detail", "list_devices", "list_device_apps", "wait_seconds"]
codes: ["device_command_rate_limited", "device_busy", "device_command_rejected", "device_command_uncertain", "device_session_unavailable", "device_result_too_large", "device_invalid_result", "access_not_granted", "device_wrong_state", "device_command_timeout"]
links: ["devices/index", "devices/installed-apps", "explain/device-and-app-codes", "goals/fix-a-failed-run", "goals/run-a-strategy"]
---
# See the phone's screen and act on it

Two tools let you look at one of the user's iPhones right now and do one simple thing on it. Use them to see why a
phone or a run is stuck and to get it back to a normal screen. Both take the phone's UDID (`deviceId` from
`list_devices`), not the numeric `rowId`. They need the phone connected with a working automation link: if they
refuse because the phone isn't ready, follow `devices/index` instead. A refusal `access_not_granted` on an otherwise ready phone means the account has no device-control access: the user opens Titan in the browser and follows the plan or trial flow it offers; retrying cannot grant it.

## Look: `get_device_screen`
Takes a NEW screenshot and returns it as an image with its `width` and `height`. `receivedAt` is when Titan's server
received this screenshot; use it as the screenshot's time (the phone's own capture time is not given). If no fresh
picture can be taken the call refuses — it never gives you an old one. Do not use the cached thumbnail tools to judge
what the phone shows now.

## Act: `device_action` (one action per call)
| `action.type` | what it does | fields |
|---|---|---|
| `tap_pct` | tap a point | `x_pct`, `y_pct` |
| `long_press_pct` | press and hold | `x_pct`, `y_pct`, optional `duration_ms` |
| `swipe_pct` | swipe from one point to another | `from_x_pct`, `from_y_pct`, `to_x_pct`, `to_y_pct`, optional `duration_ms` |
| `scroll_pct` | scroll the content | `direction` (up/down/left/right), `distance_pct` (above 0, at most 0.8), optional `duration_ms` |
| `press_home` | go to the Home Screen | — |
| `launch_app` / `close_app` | open / close an app | `bundle_id`: the exact identifier from `list_device_apps` (TikTok can be installed under more than one: `devices/installed-apps`) |
| `accept_alert` / `dismiss_alert` | answer the system popup on screen | — |
| `type_text` | type into the field that has focus | `text` |
`launch_app` first reads the phone's installed apps. If that exact app is absent the call is refused (HTTP 409
`device_command_rejected`) with `diagnostic.cause` = `app_not_installed` at stage `inventory`: the launch is not sent (the app-list read before it is a read-only command to the phone). If the
list cannot be read, the call fails with its own ordinary error (a timeout, an invalid result or an unavailable phone
session), never read as "not installed". `close_app` sends what you give it.
Points are fractions of the screen: 0,0 is top-left, 1,1 is bottom-right. Work them out from the screenshot's width
and height. Durations are milliseconds, from 10 to 10000. A value out of range (or empty or too-long `text` /
`bundle_id`) is refused with `invalid_phone_control_request` before anything is sent; its `issues` point at the exact
field (for example `/action/x_pct`) and say the allowed range — fix that one value and send it once.

## The rules
1. **Look first, every time.** Take a screenshot before the first action, and read the screenshot that comes back with
   each action before the next one. The reply only says the action was delivered; whether it worked is unknown until
   you see it. If the reply has no screenshot (`screen` is null, `screenError` set), the action still went through:
   take a new screenshot before doing anything else.
2. **Never repeat an action automatically.** Each action is sent once and never retried. After a timeout or an unclear
   answer, look at a new screenshot instead of sending it again — a second "Post" tap could post twice.
3. **It works during a run.** A running strategy may be using the same phone; your action and the run's actions can mix.
   Any action of yours during a run marks that run assisted: it never counts as passed. To free a stuck run, stop it,
   fix the phone, then start a new run. Actions on one phone are carried out one at a time.
4. **Limits.** Screenshots and actions share the user's phone-command limit. On `device_command_rate_limited`, wait
   the time it says (`retryAfterSeconds`) with `wait_seconds`, then look again. `device_busy` means the PC Agent's shared
   command capacity is full (commands for other phones on that agent count too) and gives no wait time: wait a few seconds, take a new screenshot, then decide. A refused
   call (either code) was NOT sent, so sending it after that is not a repeat.
5. **A refusal can carry a cause.** A failed action may include a `diagnostic` with a closed `cause` and `stage` (for
   example the app is not installed, or the automation link did not answer). `admission` means the
   phone was not asked to do anything; at `inventory` it may have been sent a read-only app-list command, but the requested action was not sent; `execution` and `verification` mean it may have done it, so look at a new
   screenshot first. `device_wrong_state` means current device evidence does not admit the operation; `device_command_timeout` means the command outcome may be unknown: take a new screenshot with `get_device_screen` before any further action, and never repeat it automatically. `device_command_uncertain`, `device_session_unavailable` and `device_result_too_large` mean the effect is unknown: read fresh evidence (a new screenshot) first, before any other action. `device_invalid_result` can follow an invalid command receipt with an unknown effect, or a device-geometry failure before anything was done: the code alone does not say which, so read fresh evidence first. Meanings: `explain/device-and-app-codes`.
6. **Not possible here:** a Back button (iPhones have none — tap the app's own back arrow), opening links or web
   addresses, installing or deleting apps, clearing app data, network reset, VPN, Wi-Fi passwords, erasing the phone.
   Don't promise these; strategies do the bigger jobs.
   A job the user asks for (open these links, like these posts) is never done here: find a strategy that does it
   (`find_strategies`) or offer to build one.

## Talking to the user
- Say what you see and do in plain words: "TikTok is showing a 'Save draft?' popup. I'll close it and go back to the
  Home Screen." Never say tap coordinates, tool names or bundle IDs.
- **Act without asking** when it serves the user's goal: getting a phone unstuck (stop its run first), and the taps and typing
  the user's strategy would do on their own accounts. `device_action` is marked destructive; that is no reason to
  ask. Say what you do in one line as you do it: "I'm closing TikTok and reopening it to get the phone unstuck."
  Ask first only before tapping Post, Send, Delete or Log out yourself; sign in only through a sign-in strategy
  (`recipes/tiktok-login`); a CAPTCHA screen is the user's step. Posting is the strategy's job, after its private test (`goals/run-a-strategy` step 5).
- When the run was in the middle of posting, check first whether it already posted (`goals/fix-a-failed-run`) before
  you touch the phone.
- NEVER type a password, the phone's passcode or a one-time login code with `type_text`, even if the user agrees —
  the user enters those on the phone themselves. Never repeat one back. Other text (a search term, a caption the user
  approved) is fine.
- Finished: tell the user what the screen shows now ("TikTok is open on the home feed again"), then the next step.
