---
id: cases/agent-install-and-update
kind: case
title: "Agent updates and installer failures"
summary: "Read for: agent update, update available, update failed, installer failed, reinstall the agent"
tools: ["list_device_agent_updates", "list_agent_diagnostics", "get_host_deps"]
links: ["devices/agent-update", "devices/collect-logs", "devices/connect-a-phone", "devices/fix-on-the-pc", "devices/offline-or-flapping"]
outcome: procedure
first_step: "Find the signal you read in the table on this page and follow the card it names; the shared rules F1–F8 are in devices/fix-on-the-pc."
---
# Agent updates and installer failures

Read this when the agent's release state, an update diagnostic or an installer outcome is the signal; the procedure and the verified installer (G1) stay in `devices/agent-update` and rules F1–F8 in `devices/fix-on-the-pc`.

## Signals on this page
| Signal | Meaning | Card |
|---|---|---|
| `agentRelease` `compatible` | the version is current — healthy | — |
| `agentRelease` `advisory` | a newer version exists; fine for now | UPD02 if it offers no button |
| `agentRelease` `update_required` | below the minimum: update it | `devices/agent-update` |
| `agentRelease` `version_unknown` | Titan could not read the version; read again, then update | `devices/agent-update` |
| `agentRelease` `policy_unavailable` | Titan could not decide; conclude nothing, read again later | — |
| local release "up_to_date" | healthy | — |
| local release "update_available" | permits an advisory banner; an unseen update result can take precedence, the advisory can be dismissed, and an offer can come without a download action | UPD02 |
| local release "update_required" | below the minimum | `devices/agent-update` |
| local release "unknown" | the agent cannot judge its version; read `list_device_agent_updates` | — |
| diagnostic `agent_update_installed` | Titan accepts it; current agents do not send it; confirm an update by the agent version (`list_devices`, `agentRelease.currentVersion`) | — |
| diagnostic `agent_update_failed` | Titan accepts it; current agents do not send it; confirm an update by the agent version (`list_devices`); the cause rows below are meanings from the PC's local update log | — |
| cause "installed" | the update succeeded | — |
| cause `download_failed` | no download: network, timeout or disk | `devices/agent-update` G1 |
| cause `download_mismatch` | wrong size or hash; nothing installed | `devices/agent-update` G1 |
| cause `updater_unavailable`, `updater_not_started`, `updater_refused` | the update helper is missing, did not start or refused | `devices/agent-update` G1 |
| cause `install_failed`, `install_incomplete`, `install_interrupted` | the installer did not finish | UPD03 on a Mac, else `devices/agent-update` G1 |
| cause `update_busy` | another update is running; wait about five minutes | wait about five minutes, then read the local update log (F7) |
| cause `relaunch_failed` | installed, the agent did not reopen | start it, `devices/offline-or-flapping` |
| installer: could not confirm the previous agent is fully stopped (Windows) | nothing was replaced | `devices/agent-update` after the table |
| installer: stops about the tunnel diagnostics folder (Windows) | nothing installed; permissions of the Titan program-data folder | `devices/connect-a-phone` part 1 |
| installer or uninstaller on a Mac reports failure | several causes | UPD03 |
| the app was run from Downloads or copied into Applications (Mac) | not installed by the package | UPD01 |

### UPD01 — Mac: every Systems row is red and no phone appears (app not installed properly)
Signal: python, pmd3, ffmpeg rows `missing` or "install-failed" while the agent says it is ready; agent log "sealed.verify.failed" many times and "ERR_SPAWN_TARGET"; screenshots blocked with "sealed_bundle_missing".
Seen on: macOS
Cause: the app runs from Downloads or was copied into Applications instead of being installed by the package, so the sealed runtime is refused. The packaged agent never uses the Mac's own Python. A fresh `unknown` row is not this case: the sealed runtime check can end undetermined on a proof timeout and the screenshot service then reports it unmeasured, so it is not evidence of a broken installation.
You fix it:
1. Do not use `host_deps_action` installs or the row Install buttons: they cannot help (the agent refuses typed pmd3 and sidecar installs on a Mac).
2. Reinstall from the package with G1 in `devices/agent-update` (macOS lines), after F6.
3. `get_host_deps`: the rows turn ok and the phone appears.
Ask a person when: the user approves the administrator prompt; the rows stay red after the reinstall — the zip (`devices/collect-logs`, preset install).

### UPD02 — A newer version is offered but the agent shows no Update button
Signal: local release "update_available" (or `agentRelease` `advisory`) while the agent's update view still says updated.
Seen on: any, agent below 0.22.8, after an earlier update
Cause: after one update the agent kept its old view until restarted.
You fix it:
1. F6 running-work check.
2. One clean restart: F8 stop, then the start line of `devices/offline-or-flapping`.
3. Still no button: G1 in `devices/agent-update`.
Ask a person when: the user's yes to interrupt running work.

### UPD03 — Mac: the .pkg install fails, or reports failure while the install is fine
Signal: the installer stops or shows a dialog offering Copy logs or Show logs (agent 0.29.0 and later); the PC's local update log shows cause `install_failed`, `install_incomplete` or `install_interrupted` (current agents do not send `agent_update_failed`); the installer log in the Mac's Titan Device Agent logs folder.
Seen on: macOS, agents below 0.30.5
Cause: older installers failed on a default Mac or misreported (a running agent, a port held by another program, a tunnel still starting); each was fixed one by one.
You fix it:
1. Read the release record and run G1 with the current package (`devices/agent-update`), after F6.
2. If the install left no agent: install again, then collect logs (`devices/collect-logs`, preset install).
3. `get_host_deps` until the agent reports the version.
Ask a person when: the user approves the administrator prompt; the second install also fails — the zip for their manager.
