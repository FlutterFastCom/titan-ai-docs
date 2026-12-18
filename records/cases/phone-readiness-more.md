---
id: cases/phone-readiness-more
kind: case
title: "Phone readiness cases: probes, reports and refused actions"
summary: "Read for: facet probe state, readiness report, blocked by, screen cannot be read, phone action refused, why not ready"
tools: ["device_detail", "get_device_screen", "list_device_agent_updates", "wait_seconds", "list_agent_diagnostics"]
links: ["cases/agent-connection", "cases/host-deps", "cases/phone-readiness", "cases/tunnel", "cases/wda", "devices/agent-update", "devices/collect-logs", "devices/control-the-phone", "devices/device-states", "devices/fix-on-the-pc", "devices/never-do", "devices/phone-locked", "explain/device-and-app-codes"]
outcome: procedure
first_step: "Find the signal you read in the table on this page and follow the card it names; the shared rules F1–F8 are in devices/fix-on-the-pc."
---
# Phone readiness cases: probes, reports and refused actions

Read this when a phone's `facetProbeStates`, `observability`, `readinessReports`, a screen read or a refused phone action is the signal (rules F1–F8: `devices/fix-on-the-pc`; meanings: `devices/device-states`, `explain/device-and-app-codes`). The phone's own status fields are on `cases/phone-readiness`; the facet `tunnel` is on `cases/tunnel`.

## Signals on this page
| Signal | Meaning | Card |
|---|---|---|
| facet `id` `usb`, `trust`, `ddi`, `developer_mode`, `wda` | the checks of the core chain; read the value next | PHN08 |
| facet `id` `screen_stream`, `vision` | the screen preview and the screen reading | PHN11 |
| facet `id` `wifi_profile`, `wifi_connectivity`, `supervised`, `trust_popup_blocked`, `passcode_off` | setup and network checks | PHN09 |
| facet value `disabled` | `developer_mode` is off | PHN09 |
| facet value `not_installed` | `wifi_profile` is not installed | PHN09 |
| facet value `on` | the check failed: for `trust_popup_blocked` the Trust popup is blocked, for `passcode_off` a passcode is still set | PHN09 |
| facet value `locked`, `asleep` | `screen_stream`: the phone is locked or asleep | `devices/phone-locked` |
| facet value `unavailable` | `wda` unavailable is the user's blocker; `vision` or `screen_stream` unavailable | `cases/wda`; PHN11 |
| facet value `not_connected` | `wifi_connectivity`: the phone is not on Wi-Fi | PHN09 |
| facet value `not_configured` | declared in the facet vocabulary, but the current agent's facet projections do not produce it; the setup checks publish their own observed negative values | PHN09 |
| facet value `unsupervised` | `supervised` facet: not supervised | PHN01 in `cases/phone-readiness` |
| facet value `not_applicable` | does not apply to this phone — not a fault | — |
| reason `dependency_unready`, `missing_deps` | a prerequisite is not ready or a host dependency is missing | PHN07 |
| reason `probe_timeout`, `probe_failed` | the check timed out or failed | PHN08 |
| reason `source_unavailable`, `endpoint_absent` | the probe's source or endpoint is not there | PHN08 |
| reason `install_failed`, `launch_failed` | an install or launch failed | `cases/wda` |
| reason `user_action_required` | one thing for a person to do | PHN09 |
| reason `supervision_identity_missing`, `keybag_missing` | the supervision identity or escrow keybag is not on this PC | PHN01 in `cases/phone-readiness` |
| reason `pairing_cache_stale` | declared in the facet reason vocabulary, with no current facet producer; use observed trust and health evidence for the pairing diagnosis | `cases/agent-connection` CON06 |
| reason `not_applicable` | does not apply — not a fault | — |
| reason `no_candidate_qualified` | no screenshot service candidate qualified | `cases/host-deps` HDP04 |
| `measurementState` `measuring_lost` | the measurement was lost mid-flight | PHN08 |
| `valueFreshness` `retained` | the value is old, not current; do not act on it | PHN08 |
| presentation `ok` | healthy | — |
| presentation `not_checked`, `checking` | never measured, or being measured; wait and look again | — |
| presentation `recovering`, `problem_auto` | the agent repairs or retries it itself; wait | — |
| presentation `waiting` | waits on another check; fix that one first | PHN07 |
| presentation `problem_user` | only the user can clear it | PHN09 |
| liveness `stalled`, `gated`, `prober_down` | the prober stalled, is held by a prerequisite, or is down | PHN08 |
| unmeasured reason `endpoint_absent` | not measured: the endpoint is absent | PHN08 |
| unmeasured reason `source_down` | not measured: the source is down | `cases/agent-connection` |
| unmeasured reason `disconnected` | not measured: the agent is disconnected | `cases/agent-connection` CON04 |
| report status `not_ready`, `recovering` | a readiness profile is not ready, or recovering (wait) | PHN10 |
| blocked cause `negative`, `unmeasured`, `stale`, `dependency` | confirmed bad; never measured; old; waiting on another | PHN10 |
| report profile `automation`, `screen_preview`, `supervised_provisioning`, `network_ready` | what the report judges | PHN10 |
| refusal `device_not_found` | no phone with that identifier | `explain/device-and-app-codes` |
| refusal `device_session_unavailable` | the link dropped; the action may have happened | `explain/device-and-app-codes` |
| refusal `device_command_timeout`, `device_command_uncertain` | no confirmation; it may have happened | `explain/device-and-app-codes` |
| refusal `device_busy` | the agent is full; nothing was sent | `devices/control-the-phone` |
| refusal `device_wrong_state` | the automation link is not ready; carries `retryable` | `cases/wda` |
| refusal `device_result_too_large` | the result is too large; the effect is unknown | PHN12 |
| refusal `device_invalid_result` | the phone's answer was unusable; it may have happened | PHN12 |
| refusal `devices_unavailable` | Titan's device service is unavailable; wait | `explain/device-and-app-codes` |
| refusal `device_command_rejected` | the PC Agent refused | PHN12 |
| agent refusal `path_not_allowed`, `result_too_large`, `unknown_op`, `device_not_ready` | what the agent said: the legacy command route returns each as its own top-level error code, never paired with `device_command_rejected`; the typed phone-action route returns only the generic `device_command_rejected` and does not attach these raw agent codes | PHN12 |
| error cause `unknown_operation`, `device_not_ready` | at stage `admission` the PC Agent lacks the capability; otherwise the PC Agent did not recognize the operation; the phone was not ready | PHN12 |
| refusal `device_screen_unavailable` | no screen frame available | PHN11 |
| refusal `device_vision_unavailable`, `device_vision_unmeasured` | the screen could not be read, or has no usable reading yet | PHN11 |
| screen read `screen_frame_absent` (404) | no buffered frame; it comes from the buffered JPEG reads (`screen_thumb_jpeg`, `screen_latest_jpeg`), while `get_device_screen` tries a separate fresh capture | PHN11 |
| screen read `frameState` "stalled" | the buffered frame is old; the stream stalled | PHN11 |

### PHN07 — A check waits on another, or a dependency is missing
Signal: presentation `waiting` with `waitingFor`, reason `dependency_unready` or `missing_deps`, blocked cause `dependency`, `blockedBy` naming a row or check.
Seen on: any
Cause: the check cannot run until what it depends on is ready; the one it names is the real problem.
You fix it:
1. `device_detail`: take the named blocker; a host row is fixed per `cases/host-deps` (`pmd3`, `python`, `sidecar`) or `cases/tunnel` (`tunneld`), a phone check on its own page.
2. Read again after each fix; stop when the waiting check turns `ok`.
Ask a person when: the named blocker is a user step (PHN09).

### PHN08 — A check is stuck: it timed out, lost its measurement or was never measured
Signal: reason `probe_timeout`, `probe_failed`, `source_unavailable` or `endpoint_absent`; `measuring_lost`; `retained`; liveness `stalled`, `gated` or `prober_down`; unmeasured reason `endpoint_absent`.
Seen on: any
Cause: the agent could not take a fresh measurement; the value shown may be old.
You fix it:
1. `device_detail`: confirm the report is fresh and the agent connected (`cases/agent-connection` CON04 if not).
2. Check again once after 30 seconds (`wait_seconds`); then read the local log (F7).
3. Fix the check's own prerequisite first: USB, trust, tunnel, then the automation link.
Ask a person when: two failed rounds — the Desktop zip (`devices/collect-logs`) goes to their manager.

### PHN09 — Only the user can clear it
Signal: presentation `problem_user` or reason `user_action_required`; facet `developer_mode` `disabled`, `wifi_profile` `not_installed`, `wifi_connectivity` `not_connected`, `trust_popup_blocked` or `passcode_off` `on`, `not_configured`.
Seen on: any
Cause: a setting on the phone or its Wi-Fi is not as the setup needs.
You fix it:
1. `device_detail`: read the one instruction the hint carries and say it in plain words.
2. Developer Mode: WDA13 in `cases/wda`.
3. Read again after each step the user takes.
Ask a person when: always, the user on the phone; never turn the passcode off as a fix (`devices/never-do`); a Wi-Fi profile problem — their manager.

### PHN10 — A readiness profile is not ready
Signal: `readinessReports` status `not_ready` or `recovering` for `automation`, `screen_preview`, `supervised_provisioning` or `network_ready`; blocked cause `negative`, `unmeasured` or `stale`.
Seen on: any
Cause: the profile needs several checks; each blocked entry names which and why.
You fix it:
1. `device_detail`: for each blocked entry take its check; `negative` — fix it on its page; `unmeasured` or `stale` — PHN08; `dependency` — PHN07.
2. `recovering`: wait and read again.
Ask a person when: a negative check is a user step (PHN09).

### PHN11 — The screen cannot be read
Signal: `screen_frame_absent`, `frameState` "stalled", `device_screen_unavailable`, `device_vision_unavailable` or `device_vision_unmeasured`; facet `screen_stream` or `vision` `unavailable`.
Seen on: any
Cause: no fresh frame or reading; the phone may be asleep, locked, busy or its link not ready. These refusals are read-only; nothing was changed.
You fix it:
1. `get_device_screen` once; the cached thumbnail tools never show the screen now.
2. `device_detail`: asleep or locked — `devices/phone-locked`; the link not ready — `cases/wda`.
3. Retry only the read, after a few seconds.
Ask a person when: the phone is confirmed locked or asleep (`devices/phone-locked`) — the user wakes and unlocks it; repeated on a ready phone — the Desktop zip (`devices/collect-logs`).

### PHN12 — The PC Agent refused a phone action, or its result was unusable
Signal: the legacy route's top-level `path_not_allowed`, `result_too_large`, `unknown_op` or `device_not_ready`, or a phone action's generic `device_command_rejected`; `device_result_too_large`; `device_invalid_result`; cause `unknown_operation`.
Seen on: any
Cause: `unknown_op` and `unknown_operation` — at stage `admission` the PC Agent lacks the capability; otherwise the PC Agent did not recognize the operation; `path_not_allowed` — the agent refuses what was asked; a too large or unusable result — the effect is unknown.
You fix it:
1. `get_device_screen` first; never resend blind.
2. `unknown_operation` at stage `admission`: `list_device_agent_updates`, update (`devices/agent-update`, F6 first). `unknown_op`, or `unknown_operation` at another stage: `device_detail` and `list_agent_diagnostics` first; update only if an update is available.
3. `device_not_ready`: `device_detail`, then the page of the part that is not ready.
Ask a person when: `path_not_allowed` repeats — the user's manager; the user approves the update prompt.
