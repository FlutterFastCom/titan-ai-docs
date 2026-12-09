---
id: cases/wda
kind: case
title: "WDA cases: the automation link on the phone"
summary: "Read for: automation link not ready, wda failed, build missing, download expired, not assigned, black screenshots"
tools: ["device_detail", "list_agent_diagnostics", "list_device_agent_updates", "get_device_screen", "list_device_apps", "wait_seconds"]
links: ["cases/agent-connection", "devices/agent-diagnostics", "devices/agent-update", "devices/automation-bridge", "devices/collect-logs", "devices/fix-on-the-pc", "devices/offline-or-flapping"]
outcome: procedure
first_step: "Find the signal you read in the table on this page and follow the card it names; the shared rules F1–F8 are in devices/fix-on-the-pc."
---
# WDA cases: the automation link on the phone

Read this when a phone's `wda`, its `wdaAssignment.status`, the issue `wda_not_ready`, a WDA diagnostic or a failed phone action naming the automation link is the signal (rules F1–F8: `devices/fix-on-the-pc`; the steps: `devices/automation-bridge`, `devices/agent-diagnostics`). USB, trust and the tunnel must be fine first.

## Signals on this page
| Signal | Meaning | Card |
|---|---|---|
| `wda=ready` | healthy | — |
| `wda=not_started` | not started; fix USB, trust, tunnel first; right on a locked phone | `devices/automation-bridge` step 1; WDA07 |
| `wda=installing` | being installed; wait a minute; for hours: WDA11 | WDA11 |
| `wda=launching` | being started — wait and read again | — |
| `wda=session_opening` | opening its session — wait and read again | — |
| `wda=reinstalling` | being reinstalled — wait and read again | — |
| `wda=failed` | the start failed; read `list_agent_diagnostics` | WDA06, WDA07 |
| `wda=not_signed` | not signed, or trust, lock or Developer Mode not ready; older agents (below 0.25.2) called a locked phone fatal | `devices/automation-bridge` step 4; WDA10 |
| `wda=wrong_version` | Titan could not confirm the installed app; it can follow a failed verification after a reinstall; a missing file is `build_missing` | `devices/automation-bridge` step 4; WDA12 |
| `wda=build_missing` | the build file for the assigned version is missing | WDA03 |
| `wda=download_access_expired` | the assignment's link had expired locally, or the download answered HTTP 403; a 403 alone does not prove the link expired | WDA04 |
| `wda=download_unavailable` | Titan's download answered with a server error | WDA05 |
| `wda=download_timed_out` | the download did not finish in time | WDA05 |
| `wda=unknown` | not determined; read again fresh | `devices/automation-bridge` |
| `wdaAssignment.status` `assigned` | a build is assigned — healthy; read `wda` next | — |
| `wdaAssignment.status` `missing` | no build assigned | WDA01 |
| guidance or diagnostic `wda_assignment_missing` | no build assigned (cause "no_build_assigned", stage "assignment") | WDA01 |
| diagnostic `wda_assignment_rate_limited` | the agent backs off (cause "rate_limited", stage "assignment") | WDA02 |
| diagnostic `wda_install_failed` | cause "verification_failed", stage "wda_install": the build failed its integrity check | `devices/automation-bridge` step 5; WDA12 |
| diagnostic `wda_launch_failed` | Titan accepts it; current agents do not send it | `devices/automation-bridge` |
| diagnostic `wda_proxy_timeout` | cause "timeout", stage "wda_proxy": a call to the link timed out | WDA09 |
| diagnostic `wda_proxy_rejected` | stage "wda_proxy", causes "timeout", "invalid_session", "permission", "unknown" | WDA09 |
| diagnostic `developer_service_unavailable` | Titan accepts it; current agents do not send it | `devices/agent-diagnostics` |
| issue `wda_not_ready` | the link is not ready; read the `wda` row for the value | the row above |
| refusal `wda_unreachable` | the link did not answer (cause `wda_unreachable`) | WDA14 |
| refusal `wda_error` | the link refused the command (cause `wda_rejected`) | WDA14 |
| refusal `wda_unparseable` | the link's answer was invalid | WDA14 |

### WDA01 — The phone says "Not assigned", or setup is still in progress
Signal: `wdaAssignment.status` `missing`; guidance or diagnostic `wda_assignment_missing`; cause "no_build_assigned".
Seen on: any
Cause: no build is assigned yet; manager approval takes up to 24 hours and Apple registration 12–72 hours. That is a wait, not a fault.
You fix it:
1. `device_detail`: read the assignment status and the device evidence; the setup phase shows only on the WDA app card in the web app.
2. Setup not requested: `devices/automation-bridge` step 3 — say the request goes to a Titan manager and cannot be taken back, get a yes.
3. Already requested: nothing to repair; read again later.
Ask a person when: the user presses **Request setup** after their yes; "Declined" or "Setup failed" — the user contacts Titan support.

### WDA02 — "WDA could not start" on a phone that has a build, while other phones have none
Signal: `wda_assignment_rate_limited`, cause "rate_limited"; agent log `wda.assignment.rate-limited`; `wda=failed`.
Seen on: any
Cause: phones without a build used up the agent's shared hourly allowance; the agent keeps the hold Titan names, at most one hour, in its memory.
You fix it:
1. `wait_seconds` 30, two calls a minute for a few minutes, `list_agent_diagnostics`: the hold ends by itself.
2. Still not ready after the hold: one clean agent restart (F6, F8, then its start line), then `device_detail`.
Ask a person when: the other phones have no build — their manager sets them up (WDA01); the hold lasts more than an hour — the Desktop zip (`devices/collect-logs`).

### WDA03 — `wda=build_missing`: the build file is not in Titan's storage
Signal: `wda=build_missing`; the phone shows an assignment.
Seen on: any
Cause: the assigned version has no file. The agent tries again about every minute, but only Titan can add the file.
You fix it:
1. `device_detail`: confirm the value and that `wdaAssignment.status` is `assigned`.
2. Wait 5 minutes with several `wait_seconds` calls of at most 30 seconds each (respect `mcp_wait_rate_limited`) and read again; nothing on the PC changes it.
3. Do not reinstall the agent and never install an app file by hand.
Ask a person when: it is still there after 5 minutes — the user's manager must restore or re-assign the build.

### WDA04 — `wda=download_access_expired`: the download access ran out
Signal: `wda=download_access_expired`.
Seen on: any
Cause: the link in the assignment had expired locally, or the download answered HTTP 403 (a 403 alone does not prove it expired). The agent retries by itself within seconds and gets a new link with a fresh assignment; that can take a few minutes.
You fix it:
1. `wait_seconds` 30 twice, then `device_detail`.
2. Still shown after a few minutes: `list_agent_diagnostics` for the phone and `device_detail` for the agent's report age (`cases/agent-connection`).
Ask a person when: it persists after 5 minutes with a fresh report — the user's manager.

### WDA05 — `wda=download_unavailable` or `wda=download_timed_out`
Signal: `wda=download_unavailable` or `wda=download_timed_out`.
Seen on: any
Cause: unavailable — Titan's download answered with a server error; timed out — the download did not finish within about 2 minutes (a slow or broken PC connection). The agent retries within seconds.
You fix it:
1. `wait_seconds` 30 four times, then `device_detail`.
2. Timed out and it repeats: check the PC's network (`devices/offline-or-flapping` step 2), read again.
3. Unavailable: nothing on the PC changes it; wait and read again.
Ask a person when: it persists after 5 minutes and the PC's network is fine — the user's manager.

### WDA06 — The install or first launch fails: the phone has no internet ("Unable to Verify App")
Signal: `wda=failed`; diagnostic `phone_offline_or_unverified` (cause "phone_offline_or_unverified", stage "developer_verification", remedy `phone_internet_and_developer_verification`); iOS shows "Unable to Verify App".
Seen on: any
Cause: iOS must verify the developer-signed app online.
You fix it:
1. `get_device_screen` and `device_detail`: a fresh capture can refuse while WDA is unavailable (`device_wrong_state`); with no live screenshot, ask the user to confirm on the phone that it is unlocked and shows the prompt.
2. Check the PC's own network (`devices/offline-or-flapping` step 2).
3. Read `list_agent_diagnostics` again after the user's step.
Ask a person when: always, the user on the phone: give it Wi-Fi or mobile data (check by opening a website), unlock it, wait.

### WDA07 — WDA never starts on a locked phone and looks like an install bug
Signal: `wda=not_started` or `wda=failed`; phone actions refused with `device_wrong_state`; `screen_frame_absent`; agent log `wda.lifecycle-runtime.start-failed` about every minute; `list_device_apps` returns no apps; the lock screen shows "Enter passcode for «XCTest» — Enable UI Automation".
Seen on: any
Cause: iOS gates UI Automation behind the passcode while the phone is locked.
You fix it:
1. `get_device_screen`: a fresh capture can refuse and cannot be relied on to show the XCTest prompt; the `screen_frame_absent` signal comes from a buffered JPEG read.
2. Never type the passcode. After the user unlocks, `device_detail` until `wda` is `ready`; the agent converges by itself.
Ask a person when: always, the user on the phone: unlock it and enter the passcode on the phone. To prevent it on a farm phone: Auto-Lock to Never.

### WDA08 — Black screenshots after a restart or "Reset Network Settings" while the phone reports ready and unlocked
Signal: `readiness=ready`, `screen=awake`; every `get_device_screen` image is black (about 24 KB).
Seen on: any
Cause: the automation link believes the phone is unlocked, but it sits on the lock screen.
You fix it:
1. `get_device_screen` again; confirm it is black.
2. Do not send raw lock or unlock calls to the link; there is no tool for them.
Ask a person when: always, the user on the phone: wake and unlock it by hand; then `get_device_screen` shows a normal screen.

### WDA09 — WDA freezes while TikTok or another constantly animated app is on screen
Signal: `wda_proxy_timeout` then the link cycling `ready`, `session_opening`, `unknown`; agent log `wda.proxy.timeout`, `wda.readiness.regressed`; refusals `device_wrong_state`, `device_not_ready`.
Seen on: any, older agents
Cause: the link waited for an idle screen that never came; current agents turn that wait off for every session.
You fix it:
1. `list_device_agent_updates`: update an older agent (`devices/agent-update`, F6 first).
2. `wait_seconds` 30 twice, `get_device_screen` and `device_detail` again.
Ask a person when: the user agrees to the update interruption and approves the installer prompt.

### WDA10 — The install is rejected after a certificate or team change
Signal: `wda=failed` or `wda=reinstalling` repeating; agent log (F7) names "MismatchedApplicationIdentifierEntitlement" or an error "0xe8008015".
Seen on: any, automatic from agent 0.25.2
Cause: the old automation app on the phone was signed by another certificate or team; the agent now uninstalls the previous app once and installs again.
You fix it:
1. `list_device_agent_updates`: update an older agent first (`devices/agent-update`).
2. Never install an app file by hand. `device_detail` after a few minutes.
Ask a person when: it still repeats on the newest agent — the user's manager, with the Desktop zip (`devices/collect-logs`).

### WDA11 — Setup stuck at "installing" for hours, or never ready after Forget then Add phone
Signal: `wda=installing` for hours, or `wda=not_started` for 25 minutes after Forget and Connect with tunnel `ready` and no assignment fetch.
Seen on: macOS, agent below 0.21.2
Cause: the agent blocked its own automation start after Forget or reconnect.
You fix it:
1. `list_device_agent_updates`: update an older agent (`devices/agent-update`, F6 first).
2. Do not re-pair or reinstall.
Ask a person when: it stays stuck on the newest agent — the user's manager retries or moves the build.

### WDA12 — `wrong_version` or "verification_failed" long after setup: the build failed verification
Signal: `wda=wrong_version`, or `wda_install_failed` with cause "verification_failed", on a phone that worked before.
Seen on: any
Cause: `wrong_version` can follow a failed verification after a reinstall, and `wda_install_failed` with "verification_failed" can report that the downloaded bytes failed the integrity check. A missing build file is a separate outcome (`build_missing`, WDA03).
You fix it:
1. `device_detail` and `list_agent_diagnostics`: confirm the assignment and that USB, trust and tunnel are fine.
2. Never install an app file by hand or reinstall the agent.
Ask a person when: always — the user's manager checks the assigned build and re-uploads or re-assigns it if it is damaged.

### WDA13 — The Developer Mode switch is missing, or stays red after turning it on
Signal: `developerMode` check `fail` (or facet `developer_mode` `disabled`); the user finds no Developer Mode row in Settings; after enabling it the row stays red for about 2 minutes.
Seen on: any, often a freshly erased phone
Cause: iOS hides the switch until a developer tool asks for it; the agent asks once when it first finds it off (at most once per 5 minutes).
You fix it:
1. `device_detail`: read the `developerMode` check; read again 3 minutes after the user's steps — it turns green by itself.
2. Never run a pymobiledevice3 command yourself (F4).
Ask a person when: always, the user on the phone: Settings, Privacy & Security, Developer Mode, turn it on, restart, confirm; the switch never appears — their manager.

### WDA14 — A phone action fails with `wda_unreachable`, `wda_error` or `wda_unparseable`
Signal: refusal code `wda_unreachable`, `wda_error` or `wda_unparseable`; `diagnostic.cause` `wda_unreachable` or `wda_rejected`.
Seen on: any
Cause: the automation link did not answer, refused the command or answered with something unusable; the action may have happened.
You fix it:
1. `get_device_screen` first, never resend blind.
2. `device_detail`: a `wda` value that is not `ready` has its own row above; `ready`: wait and look once more.
Ask a person when: the screen shows a prompt only the phone can answer, the user taps it; repeated on a ready phone — the Desktop zip (`devices/collect-logs`).
