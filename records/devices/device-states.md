---
id: devices/device-states
kind: reference
title: "What a phone's status means (for you)"
summary: "Read for: what does ready mean, device status, stale, disconnected, blocked, fresh"
tools: ["get_device_summary", "list_devices", "device_detail", "list_agent_diagnostics", "get_device_screen"]
links: ["cases/host-deps", "cases/wda", "devices/agent-update", "devices/automation-bridge", "devices/collect-logs", "devices/control-the-phone", "devices/fix-on-the-pc", "devices/host-deps", "devices/offline-or-flapping", "devices/phone-locked", "devices/phone-not-detected", "devices/tunnel-down", "explain/device-and-app-codes"]
---
# What a phone's status means (for you)

You read the state and fix what you can yourself; the shared rules F1–F8 are in `devices/fix-on-the-pc`. Ask the user only for a touch on the phone.

## Freshness — check it first
| value | meaning | what to do |
|---|---|---|
| fresh | the PC Agent's current session reported within the last ~2 minutes | now read readiness — fresh is NOT ready |
| stale | the agent is connected but its report is old, or it came from a previous session (even under two minutes old): freshness needs a current-session match | don't trust the old values; see `devices/offline-or-flapping` |
| disconnected | no live agent connection | the agent is closed or offline; it does NOT mean the phone was unplugged |
| missing | never reported | the agent has not seen it yet |
Two fields on a phone's status say the same thing in numbers: `evidenceAgeMs` is how old Titan's latest report is
(null when it never got one) and `lastKnown` is true for any old report that is still shown (stale or disconnected),
false for fresh and for missing. A phone with `lastKnown: true` is shown as not ready whatever its old values say, and
the parts below are what the agent last reported, not what the phone is doing now. Never call such a phone connected or
ready; tell the user how old the evidence is ("last heard from it 20 minutes ago") and fix the agent side first
(`devices/offline-or-flapping`). Titan itself refuses phone commands on last-known evidence: do not act on the phone until
`lastKnown` is false and readiness is ready.
Summary counts: `ready` = fresh AND ready; `blocked` = fresh phones that are not ready; `unknown` = every phone without
fresh evidence (stale, disconnected or no snapshot), so those phones are not counted under `blocked`.
For that older evidence `sourceHealth` can report `source_unavailable` with the recovery hint `await_agent_reconnect`:
that is a source-health signal of its own, independent of the phone's last reported USB value.

## The phone's stages
`detached` (not plugged / not seen). For a plugged-in phone the attached-device snapshot takes its lifecycle from trust: `attached`, or
`trust_pending` (user must tap Trust). Later progress is reported separately by readiness and the tunnel and WDA parts below, not by
`tunnel_starting`, `wda_starting` or `ready`. Also: `busy` (used internally by the device actor; the attached-phone status reports `attached` or `trust_pending` from trust, so this lifecycle is not a run-activity signal:
`devices/control-the-phone`), `recovering` (Titan is fixing it — wait),
`quarantined` (recovery gave up — read why with `list_agent_diagnostics` and F7, fix the cause, then the Desktop zip in `devices/collect-logs`), `unknown` (no evidence yet).

## Parts of the connection (from `device_detail`)
| part | values | plain fix |
|---|---|---|
| USB | attached, detached, unknown | you check it first; the user replugs or changes the cable → `devices/phone-not-detected` |
| trust | trusted, pending, untrusted, unknown | the user unlocks the phone and taps Trust |
| tunnel | not_started, starting, ready, failed, paused, unknown | you fix it: `devices/tunnel-down` |
| automation bridge (WDA) | not_started, installing, launching, session_opening, ready, failed, not_signed, wrong_version, reinstalling, build_missing, download_access_expired, download_unavailable, download_timed_out, unknown | you read and fix it: `devices/automation-bridge`; the build and download values: `cases/wda` WDA03–WDA05 |
| screen | awake, asleep, unknown (or null) | check the screen first; only a confirmed locked phone is the user's step → `devices/phone-locked` |
| developer disk (DDI) | mounted, not_mounted, mounting, unknown | usually resolves itself; Developer Mode must be on |
| supervision | supervised, unsupervised, unknown | needed only for some tools (e.g. network reset); never a reason to erase |

## Issue codes you may see
Every `StatusIssueCode` has a line saying what you do. After each fix read again.
| code | what you do |
|---|---|
| `auth_missing`, `auth_invalid` | the PC Agent's sign-in is the problem: check `devices/agent-update` (`list_device_agent_updates`) before any re-pair; update it yourself if it is below the minimum; never make a new pairing code |
| `host_dep_missing` | read `get_host_deps` and fix the row yourself: `devices/host-deps` |
| `host_dep_undetermined` | the agent could not decide whether a dependency is present and checks again by itself: read `get_host_deps` again and act only on what the new read shows (`cases/host-deps` HDP05) |
| `device_trust_pending` | ask the user to unlock the phone and tap Trust (a touch on the phone), then read again |
| `tunnel_failed` | `devices/tunnel-down`: you run the typed restart |
| `wda_not_ready` | `devices/automation-bridge` |
| `presence_uncertain` | the backend suppresses this code from a phone's public issue, so it does not appear there; if the agent seems unsure the phone is plugged in: you check that the agent is running (F7, `devices/offline-or-flapping`); the user checks the cable and unlocks the phone |
| `recovery_in_progress` | Titan is fixing it: wait and read again |
| `quarantined` | recovery gave up: read why with `list_agent_diagnostics` and F7, fix the cause, then the Desktop zip (`devices/collect-logs`) |
| `observability_lost`, `presence_source_down` | Titan lost sight of the phone; this does not mean it is gone: you check and start the agent (`devices/offline-or-flapping`) |
| `unknown` | cause unknown: read `device_detail`, `list_agent_diagnostics` and the PC locally (F7); fix what they show; two failed rounds → the Desktop zip |

## What to do next (`guidance` on the phone)
`device_detail` and `list_devices` carry a short `guidance` list: at most one action per problem, in this order:
no automation build assigned → status never received → status old → agent disconnected → then, for a fresh report,
USB, Trust, screen asleep, automatic recovery, or "cause unknown". Missing, old and disconnected stop the list there.
Each entry has a code, an action (`wait`, `check_phone_usb`, `reconnect_agent`, `ask_administrator`) and a sentence.
A hint in `guidance` is evidence, not a step for the user: decide whether it is a touch on the phone (the user) or a fix
on the PC (you). `check_phone_usb` → you check the USB first (`devices/phone-not-detected`), the user replugs;
`reconnect_agent` → you bring the agent back (`devices/offline-or-flapping`); `wait` → wait and read again.
With `wda_assignment_missing`, `ask_administrator` means the setup request in `devices/automation-bridge` step 3.
Meanings and who can fix each: `explain/device-and-app-codes`.

## Hints on each part (`presentation`, when the PC Agent sends one)
`ok` → fine · `not_checked`, `checking`, `recovering`, `problem_auto` → Titan is on it: wait and look again ·
`waiting` with `waitingFor` → it waits for that other part; fix that one first · `problem_user` with
`instruction: true` → one thing for a person to do (the web app shows the same instruction, e.g. "Unlock
the phone and tap Trust."): a touch on the phone is the user's, a step on the PC is yours · no hint or `unknown` → use the values and reasons below. A hint is advice, not a readiness verdict.
In a fresh report `tunnel_failed` is shown only while the tunnel is really failed now; an old failure that the agent's current check
overrules is dropped. A stale or disconnected report can keep the previous `tunnel_failed` as last-known evidence.

Reasons on a part: `dependency_unready`/`missing_deps` → fix what it is blocked by first · `probe_timeout`/
`probe_failed` → check again once, then read the local log (F7) · `user_action_required` → follow that part's instruction ·
`install_failed`/`launch_failed` → read the local log (F7) and `list_agent_diagnostics`; two failed rounds → the Desktop zip.
