---
id: cases/host-deps
kind: case
title: "Host dependency cases: what the PC needs"
summary: "Read for: dependency missing, systems tab, python missing, screenshot service, ffmpeg, host_deps_action refused"
tools: ["get_host_deps", "host_deps_action", "list_agent_diagnostics", "wait_seconds"]
links: ["cases/agent-connection", "cases/phone-readiness-more", "cases/tunnel", "cases/usb-and-trust", "devices/agent-update", "devices/collect-logs", "devices/fix-on-the-pc", "devices/host-deps"]
outcome: procedure
first_step: "Find the signal you read in the table on this page and follow the card it names; the shared rules F1–F8 are in devices/fix-on-the-pc."
---
# Host dependency cases: what the PC needs

Read this when a row of `get_host_deps` other than tunneld, `amds` and `usbmux`, its summary, an undetermined check or a refused `host_deps_action` is the signal (rules F1–F8: `devices/fix-on-the-pc`; row by row: `devices/host-deps`). Tunneld: `cases/tunnel`; `amds` and `usbmux`: `cases/usb-and-trust`.

## Signals on this page
| Signal | Meaning | Card |
|---|---|---|
| row `id` `python`, `pmd3`, `sidecar_deps`, `screenshot_daemon`, `wintun`, `ffmpeg` | the rows this page covers; `wintun` is Windows only | the state below |
| row state `ok` | healthy | — |
| row state `missing` | missing or not running | HDP01; `python` HDP02 on Windows, else `devices/host-deps`; `wintun` HDP03; `screenshot_daemon` HDP04 |
| row state `installing` | an install is running; wait about a minute, read again | — |
| row state "install-failed" | the install did not finish | HDP01; `python` HDP02 |
| row state `unknown` | an undetermined probe can set issue `host_dep_undetermined`; a check in progress also uses `unknown` and normally clears the issue while `checking` is true | HDP05 |
| row `checking` true | being checked now — read again | HDP05 |
| row applicability `applicable` | the row applies on this PC — healthy | — |
| row applicability `unsupported_on_host` | not supported on this system; not a fault | — |
| row applicability `not_required_for_agent` | a compatibility value with no current producer: current agent rows are `applicable` or `unsupported_on_host`; not a fault | — |
| row applicability `unknown` | the current applicability rule does not produce it; a current agent can report row state `unknown` while applicability stays `applicable`; read again fresh | HDP05 |
| `unavailableReason` `no_candidate_qualified` | no screenshot service candidate qualified (`get_host_deps` serves the field as `unavailableReason`; `unavailable_reason` is the agent-side spelling) | HDP04 |
| `unavailableReason` `asset_missing` | a bundled file is missing | HDP04 |
| `unavailableReason` `port_occupied_unhealthy` | an unhealthy process holds the service port | HDP04 |
| `unavailableReason` `restart_budget_exhausted` | the agent gave up restarting it | HDP04 |
| `unavailableReason` `invalid_install_location` | shown on the `python` row, not the screenshot row: the agent runs outside its packaged folder | HDP04 step 2 |
| issue `host_dep_missing` | a dependency is missing; read the row | HDP01 |
| issue `host_dep_undetermined` | the agent could not decide whether a dependency is present | HDP05 |
| `summary.state` `ready` | all required rows ok — healthy | — |
| `summary.state` `installing` | a dependency is installing; wait and read again | — |
| `summary.state` `blocked` | a required row blocks; fix the row another row waits on first | HDP01 |
| `summary.state` `stale` | the host report is old | `cases/agent-connection` CON04 |
| `summary.state` `unknown` | host status not known; read again fresh | HDP05 |
| `summary.state` `no_agent` | no paired agent | `cases/agent-connection` CON01 |
| `snapshot.state` `fresh` | the report is current — healthy | — |
| `snapshot.state` `stale` | the report is old; its rows are last known | `cases/agent-connection` CON04 |
| `snapshot.state` `missing` | no report yet | `cases/agent-connection` CON01 |
| facet `blockedBy` or `dependsOn` `pmd3`, `python` | the phone check waits on that row | HDP01, HDP02 |
| facet `blockedBy` or `dependsOn` `sidecar` | waits on `sidecar_deps` | HDP01 |
| facet `blockedBy` or `dependsOn` `supervision_identity` | waits on the supervision identity; nothing on the PC installs it | `cases/phone-readiness-more` |
| facet `blockedBy` or `dependsOn` `discovery_source` | waits on the phone-presence source | `cases/phone-readiness-more` |
| facet `blockedBy` or `dependsOn` `tunneld` | waits on tunneld | `cases/tunnel` |
| `host_deps_action` refusal `unsupported_dep_action` (422) | that row and action pair has no typed fix | HDP06 |

### HDP01 — A row is missing or its install failed (`pmd3`, `sidecar_deps`, `ffmpeg`)
Signal: row state `missing` or "install-failed"; issue `host_dep_missing`; `summary.state` `blocked`.
Seen on: any
Cause: the tool is not installed, or its install did not finish.
You fix it:
1. `get_host_deps`: the snapshot must be fresh; fix the row another row is blocked on first.
2. `host_deps_action` with `install` for that row. The agent refuses a typed `pmd3` or `sidecar_deps` install on macOS and admits a typed `ffmpeg` install only on Linux.
3. `wait_seconds` 30, read `get_host_deps` until the row is ok. Still broken or refused: macOS, and Windows for `pmd3` and `sidecar_deps`, reinstall per `devices/agent-update`; Windows `ffmpeg` and Linux: only the command the row lists, through F5.
Ask a person when: two failed rounds — the Desktop zip (`devices/collect-logs`) goes to their manager; the user approves the administrator prompt.

### HDP02 — `python` or `pmd3` went missing after someone installed Python on the PC
Signal: within about 4 minutes the `python` and `pmd3` rows flip from ok to `missing`; the PC has its own Python or pymobiledevice3 on the PATH.
Seen on: Windows
Cause: current Windows checks prove only Titan's own sealed Python and pmd3, so a Python on the PC's PATH is not the cause; the sealed copy failed its check.
You fix it:
1. Still `missing` a few minutes later: reinstall per `devices/agent-update`; `get_host_deps` until ok.
Ask a person when: the reinstall's installer prompts need the user's approval.

### HDP03 — The `wintun` row is missing
Signal: `wintun` row `missing`; no typed WinTun install runs, so the row is never marked "install-failed".
Seen on: Windows
Cause: the `wintun` row shares the sealed-Python verdict, so it goes `missing` together with `python` and `pmd3` when the sealed runtime fails.
You fix it:
1. Reinstall per `devices/agent-update` (F6 first); never download the driver yourself.
2. `get_host_deps` until the row is ok.
Ask a person when: the user approves the installer prompt; two failed rounds — the Desktop zip (`devices/collect-logs`).

### HDP04 — The screenshot service is unavailable (`screenshot_daemon`)
Signal: `screenshot_daemon` row `missing` with an `unavailableReason`.
Seen on: any
Cause: it depends on the reason.
You fix it:
1. `no_candidate_qualified`: fix `python` first (HDP02).
2. `asset_missing`: reinstall per `devices/agent-update`. `invalid_install_location` is attached to the `python` row, not this one: reinstall per `devices/agent-update` as well.
3. `port_occupied_unhealthy`: identify the owner of port 9001 per `devices/host-deps`; if it is not Titan's, tell the user which program holds it and never stop it; if it is Titan's, one clean agent restart (F6, F8, start line).
4. `restart_budget_exhausted`: collect the logs (`devices/collect-logs`), then one clean restart.
Ask a person when: a foreign program holds the port — the user decides about their program; two failed rounds — the Desktop zip goes to their manager.

### HDP05 — A row is `unknown`, still `checking`, or the agent says `host_dep_undetermined`
Signal: row state `unknown` with issue `host_dep_undetermined`, or `checking` true, or applicability `unknown`.
Seen on: any
Cause: the agent could not decide whether the dependency is present (a probe that timed out or gave no usable answer); it checks again by itself.
You fix it:
1. `wait_seconds` 30, then `get_host_deps` again until the next check finished.
2. Act only on what the new read shows. Never install or restart over an undetermined row.
3. Still `unknown` after two reads a few minutes apart: `list_agent_diagnostics` with no device filter, then `devices/collect-logs`.
Ask a person when: two failed rounds — the Desktop zip goes to their manager.

### HDP06 — `host_deps_action` is refused with `unsupported_dep_action`
Signal: HTTP 422 `unsupported_dep_action`.
Seen on: any
Cause: only five pairs have a typed fix: `tunneld` with `start` or `restart`, and `install` for `pmd3`, `sidecar_deps` or `ffmpeg`.
You fix it:
1. Send no other pair; nothing was changed.
2. For the row, use its page: `python`, `wintun`, `screenshot_daemon` above; `amds`, `usbmux` in `cases/usb-and-trust`.
Ask a person when: never for this refusal alone.
