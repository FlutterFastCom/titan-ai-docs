---
id: devices/host-deps
kind: case
title: "Systems shows something missing"
summary: "Read for: systems, host deps, missing dependency, python missing, ffmpeg, wintun, screenshot service"
tools: ["get_host_deps", "host_deps_action"]
links: ["devices/agent-update", "devices/collect-logs", "devices/fix-on-the-pc", "devices/offline-or-flapping", "devices/phone-not-detected", "devices/tunnel-down", "devices/usb-service-windows"]
outcome: procedure
first_step: "Start with get_host_deps and check the snapshot is fresh (an offline agent shows its last known rows). Fix the row another row is blocked on first. After each fix, read get_host_deps again until the row is ok."
---
# Systems shows something missing

The **Systems** tab of **PC Agent** lists what the PC needs: python, pmd3, sidecar_deps, tunneld, screenshot_daemon,
ffmpeg, on Windows also amds (Apple Mobile Device Support) and wintun, and on Linux also usbmux. You read the rows with
`get_host_deps` and fix them yourself; the shared rules F1–F8 are in `devices/fix-on-the-pc`. States: ok, missing,
installing, install-failed, unknown (checking is separate).

Start with `get_host_deps` and check the snapshot is fresh (an offline agent shows its last known rows). Fix the row
another row is blocked on first. After each fix, read `get_host_deps` again until the row is ok.

## One row at a time
- **python** — read: the row's state and reason. Fix: on Windows and macOS it is Titan's own packaged copy, so reinstall
  per `devices/agent-update` (never a separate Python, pip, Homebrew or winget install for it); on Linux run the row's
  command from `get_host_deps` through F5. Verify: the row is ok.
- **pmd3**, **sidecar_deps**, **ffmpeg** — read: the row and its reason. Fix: `host_deps_action` with install for that
  row (the agent refuses typed pmd3 and sidecar_deps installs on macOS, and admits a typed ffmpeg install only on
  Linux). Still broken after it, or refused: on macOS (and on Windows for pmd3 and sidecar_deps) it is Titan's own
  packaged copy, so reinstall per `devices/agent-update`; Windows ffmpeg is outside that packaged copy, so run the
  install command its row lists, through F5; on Linux run only a command the row lists, through F5. Verify: the row is ok. After two failed
  rounds, `devices/collect-logs`.
- **tunneld** — read: the row and the phone's tunnel state. Fix: `devices/tunnel-down`. Verify: the tunnel shows ready.
- **wintun** (Windows) — read: the row. Fix: Titan's own packaged copy, so reinstall per `devices/agent-update`.
  Verify: the row is ok.
- **amds** (Windows) — read: the row. Fix: `devices/usb-service-windows`. Verify: the service is `Running` and the phone
  appears.
- **usbmux** (Linux) — read: the row. Fix: `devices/phone-not-detected`. Verify: the row is ok and the phone appears.
- **screenshot_daemon** — read: the row's reason. Fix by reason:
  - `no_candidate_qualified` — screenshots need a supported Python: fix python first.
  - `asset_missing` — reinstall per `devices/agent-update`. `invalid_install_location` is attached to the `python` row, not this one: reinstall the same way.
  - `port_occupied_unhealthy` — find what holds port 9001: `Get-NetTCPConnection -State Listen -LocalPort 9001` on
    Windows, `lsof -nP -iTCP:9001 -sTCP:LISTEN` on macOS, `ss -ltnp 'sport = :9001'` on Linux. It is Titan's when the
    owner is the PC Agent from the process line in F7, or Titan's own screenshot sidecar (a separate Python process; on
    macOS the agent recognises its own sidecar by user, executable and command line). If it is not Titan's, tell the user which program holds the port
    and never kill it. If it is Titan's, restart the PC Agent once: the restart in `devices/offline-or-flapping` (F8
    stop, then its start line).
  - `restart_budget_exhausted` — collect the logs first (`devices/collect-logs`), then one agent restart the same way.
  - `unknown` — `devices/collect-logs`.
  Verify: the row is ok in a fresh read.

## While waiting
State `installing`, or the action result `busy` (a command is already running): wait about a minute and read again.
State `unknown`: read again fresh, then collect the logs.
