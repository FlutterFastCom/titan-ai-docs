---
id: devices/device-states
audience: both
intents: [what does ready mean, device status, stale, disconnected, blocked, fresh]
tools: [get_device_summary, list_devices, device_detail]
---
# What a phone's status means (for you)

## Freshness — check it first
| value | meaning | what to do |
|---|---|---|
| fresh | the PC Agent reported within the last ~2 minutes | now read readiness — fresh is NOT ready |
| stale | the agent is connected but its report is old | don't trust the old values; see `devices/offline-or-flapping` |
| disconnected | no live agent connection | the agent is closed or offline; it does NOT mean the phone was unplugged |
| missing | never reported | the agent has not seen it yet |
Two fields on a phone's status say the same thing in numbers: `evidenceAgeMs` is how old Titan's latest report is
(null when it never got one) and `lastKnown` is true for any old report that is still shown (stale or disconnected),
false for fresh and for missing. A phone with `lastKnown: true` is shown as not ready whatever its old values say, and
the parts below are what the agent last reported, not what the phone is doing now. Never call such a phone connected or
ready; tell the user how old the evidence is ("last heard from it 20 minutes ago") and fix the agent side first
(`devices/offline-or-flapping`). Titan itself refuses phone commands on last-known evidence: do not act on the phone until
`lastKnown` is false and readiness is ready.
Summary counts: `ready` = fresh AND ready; `blocked` = every phone that is not ready (stale and disconnected included);
`unknown` currently never increments — zero unknown proves nothing.

## The phone's stages
`detached` (not plugged / not seen) → `attached` → `trust_pending` (user must tap Trust) → `tunnel_starting` →
`wda_starting` → `ready`. Also: `busy` (doing a run — don't interfere unless the run is stuck:
`devices/control-the-phone`), `recovering` (Titan is fixing it — wait),
`quarantined` (recovery gave up — collect logs), `unknown` (no evidence yet).

## Parts of the connection (from `device_detail`)
| part | values | plain fix |
|---|---|---|
| USB | attached, detached, unknown | plug in / other cable → `devices/phone-not-detected` |
| trust | trusted, pending, untrusted, unknown | unlock and tap Trust |
| tunnel | not_started, starting, ready, failed, paused, unknown | `devices/tunnel-down` |
| automation bridge (WDA) | not_started, installing, launching, session_opening, ready, failed, not_signed, wrong_version, reinstalling, unknown | `devices/automation-bridge` |
| screen | awake, asleep, locked, unknown | wake / unlock → `devices/phone-locked` |
| developer disk (DDI) | mounted, not_mounted, mounting, unknown | usually resolves itself; Developer Mode must be on |
| supervision | supervised, unsupervised, unknown | needed only for some tools (e.g. network reset); never a reason to erase |

## Issue codes you may see
`device_trust_pending` → tap Trust · `tunnel_failed` → `devices/tunnel-down` · `wda_not_ready` → `devices/automation-bridge` ·
`host_dep_missing` → `devices/host-deps` · `recovery_in_progress` → wait and look again · `quarantined` → `devices/collect-logs` ·
`observability_lost` / `presence_source_down` → Titan lost sight of it; this does not mean the phone is gone ·
`auth_missing` / `auth_invalid` → the PC Agent's sign-in is the problem; do NOT tell the user to re-pair before checking
`devices/agent-update`.

## What to do next (`guidance` on the phone)
`device_detail` and `list_devices` carry a short `guidance` list: at most one action per problem, in this order:
no automation build assigned → status never received → status old → agent disconnected → then, for a fresh report,
USB, Trust, screen asleep, automatic recovery, or "cause unknown". Missing, old and disconnected stop the list there.
Each entry has a code, an action (`wait`, `check_phone_usb`, `reconnect_agent`, `ask_administrator`) and a sentence.
With `wda_assignment_missing`, `ask_administrator` means the setup request in `devices/automation-bridge` step 3.
Meanings and who can fix each: `explain/device-and-app-codes`.

## Hints on each part (`presentation`, when the PC Agent sends one)
`ok` → fine · `not_checked`, `checking`, `recovering`, `problem_auto` → Titan is on it: wait and look again ·
`waiting` with `waitingFor` → it waits for that other part; fix that one first · `problem_user` with
`instruction: true` → this is the one thing the user must do (the web app shows the same instruction, e.g. "Unlock
the phone and tap Trust.") · no hint or `unknown` → use the values and reasons below. A hint is advice, not a readiness verdict.
`tunnel_failed` is shown only while the tunnel is really failed now; an old failure that the agent's current check
overrules is dropped.

Reasons on a part: `dependency_unready`/`missing_deps` → fix what it is blocked by first · `probe_timeout`/
`probe_failed` → check again once, then logs · `user_action_required` → follow that part's instruction ·
`install_failed`/`launch_failed` → logs.
