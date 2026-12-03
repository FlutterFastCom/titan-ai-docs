---
id: devices/agent-update
audience: both
intents: [agent update, update required, agent stopped, agent not running, new version, reinstall the agent, installer failed]
tools: [list_device_agent_updates, list_agent_diagnostics, get_host_deps, list_devices, list_user_runs, list_queues]
---
# The PC Agent is stopped or needs an update

You do this yourself; the shared rules F1–F8 are in `devices/fix-on-the-pc`. The user only agrees to interrupt work,
approves prompts, and presses the agent window's own button when it offers one.

1. **You:** `list_device_agent_updates`. `update_required` = below the minimum: it must be updated. `advisory` = a newer
   one exists; fine for now. `complete=false` = Titan could not decide; don't conclude anything.
2. Agent not running → start it (`devices/offline-or-flapping` step 2). "Connection issue" on the **PC Agent** page only
   means Titan couldn't refresh the status: read again, change nothing on the PC. Reading again is your step, never the
   user's.
3. **Update:** an update stops everything the phones are doing, so get the user's yes first (F6: `list_user_runs`,
   `list_queues`). Then:
   - If the agent's own window offers **Update to** a newer version or **Update now**, ask the user to press it and
     confirm — you cannot press it. The agent closes and opens again.
   - No such button, or the update fails: G1 below.
4. **After any update:** read the agent process (F7); if the agent did not come back, start it
   (`devices/offline-or-flapping`, one copy only). Then confirm a fresh report and the new version
   (`list_device_agent_updates`, `get_host_deps`).
5. Keep the existing pairing — an update never needs a new pairing code.

On Windows the installer stops the running agent by itself first. If it says it could not confirm the previous agent is
fully stopped, nothing was replaced: stop the agent the clean way (F8 steps 1–4; the tray icon's **Quit agent** only
when F8 cannot), then run the installer again.

## When `agent_update_failed` is reported
Read `cause` (`list_device_agent_updates`, `list_agent_diagnostics`). Exactly one next step each:
| `cause` | what happened | next step |
|---|---|---|
| `download_failed` | the agent could not download: network, timeout, server status or disk | G1 once (it downloads with your own connection) |
| `download_mismatch` | the agent's download had the wrong size or hash; nothing was installed | G1 once with a fresh download; G1's own mismatch rule applies; never accept a file that does not match |
| `updater_unavailable` | the agent's update helper task is missing, mismatched, or this system has none | G1, which re-registers it. Linux: no installer is published — say so and stop |
| `updater_not_started` | the helper task did not start | G1 |
| `updater_refused` | the helper refused the request, version, signature or installer | G1 with the record's installer, never a retry of the same update |
| `update_busy` | another update is already running | wait about five minutes, read `list_device_agent_updates` and `list_agent_diagnostics` again; never G1 while busy |
| `install_failed`, `install_incomplete`, `install_interrupted` | the installer did not finish; the PC may have no working agent | G1 |
| `relaunch_failed` | installed, but the agent did not reopen | start the agent (`devices/offline-or-flapping`) |

A second failed round on the same cause: build the Desktop zip (`devices/collect-logs`). Each wait-and-read on
`update_busy` is a round.

## G1 — Verified installer (install, reinstall, manual update)
You run every step. The user approves the administrator prompt and, on Windows, clicks through the installer's window.
`<base>` is the agent's address (F8). Linux, or a PC with no published installer: say that no installer is published,
and stop.
1. **Is the agent updating by itself?** Read:
   - Windows: `curl.exe --noproxy '*' --fail --max-time 5 <base>/api/update`
   - macOS: `curl --noproxy '*' --fail --max-time 5 <base>/api/update`

   While its `state` is `downloading`, `starting` or `installing`, the agent's own update is running: wait about five
   minutes and read again; never start G1 then. No answer (no agent yet, not running, or an older agent that answers
   404) or any other state: nothing is running, go on.
2. **Read the release record** from the Titan server your tools use, with no Authorization header (the route is public
   and refuses an API key):
   - Windows: `curl.exe --fail -s https://<the Titan server your tools use>/v1/public/agent-release`
   - macOS: `curl --fail -s https://<the Titan server your tools use>/v1/public/agent-release`

   It lists `platforms[]`, each with `os` and `release {version, downloadUrl, sizeBytes, sha256}`. A 429 or 503
   `agent_release_policy_unavailable` is not a mismatch and not "no release": wait and read again.
3. **Pick the OS:** the row whose `os` is `windows` or `macos` — the PC's `platform.os` from `get_host_deps`, or the
   terminal's own OS before pairing. No row, `release: null`, or Linux: no installer is published — say so and stop.
4. **Download** `downloadUrl` to a path without spaces that keeps the `.exe` or `.pkg` ending:
   - Windows: `curl.exe --fail -L -o <file> <downloadUrl>`
   - macOS: `curl --fail -L -o <file> <downloadUrl>`
5. **Check the size and the SHA-256**, compared in lowercase (the record's `sha256` is lowercase hex):
   - Windows: `(Get-Item <file>).Length` must print `<sizeBytes>`, and
     `(Get-FileHash -Algorithm SHA256 <file>).Hash.ToLowerInvariant() -eq '<sha256>'` must print `True`.
   - macOS: `stat -f%z <file>` must print `<sizeBytes>`, and `shasum -a 256 <file> | cut -d' ' -f1` must print exactly
     `<sha256>`. Linux: `sha256sum <file> | cut -d' ' -f1` must print exactly `<sha256>`.

   Mismatch: delete the file (`Remove-Item -LiteralPath <file> -Force` on Windows, `rm <file>` on macOS), then download
   once more from the record. A second mismatch: delete it, never run it, and build the Desktop zip
   (`devices/collect-logs`).
6. **Running work (F6):** installing stops the agent. If work is running on a phone of that PC, say it will be
   interrupted and wait for the user's yes.
7. **Run it elevated**; the user approves the prompt:
   - Windows: `Start-Process -FilePath <file> -Verb RunAs -Wait` — after the prompt the installer's window opens and
     the user clicks through it; add no silent switches.
   - macOS: `osascript -e 'do shell script "installer -pkg <file> -target /" with administrator privileges'`
8. **Start and confirm.** Read the agent process (F7): the installer may already have opened the agent. Start it only if
   it is not running (`devices/offline-or-flapping`), one copy only. Then confirm the version equals the record's
   `version`:
   - **First install** (this PC was never paired): the agent's own page, `<base>/api/status` (the F7 agent status
     line), shows the installed version. Then go on to pairing (`devices/connect-a-phone` part 2). This check is not a fix
     round and never counts toward F2's two failed rounds.
   - **Update or reinstall of a paired agent:** a fresh report (`list_device_agent_updates`, `get_host_deps`).

No terminal on that PC: give the user **Download PC Agent** in the web app (or **Download agent** on the agent's page),
the same steps (run it, approve the prompt, open the agent), and read the version the same way.
