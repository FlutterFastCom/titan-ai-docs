---
id: devices/host-deps
audience: both
intents: [systems, host deps, missing dependency, python missing, ffmpeg, wintun, screenshot service]
tools: [get_host_deps]
---
# Systems shows something missing

The screen is **Systems**, a tab of **PC Agent**. The PC needs: python, pmd3, sidecar_deps, tunneld, screenshot_daemon,
ffmpeg, on Windows also amds (Apple Mobile Device Support) and wintun, and on Linux also usbmux. States: ok, missing, installing, install-failed, unknown (checking is separate).

1. **You:** `get_host_deps` — check the snapshot is fresh first (an offline agent shows its last known rows). Fix what
   a row is blocked on first.
2. **User:** "Open **PC Agent** in the left menu, tab **Systems**, and use the button next to the item (**Check**,
   **Install**, **Start** or **Repair** — whichever is shown)."
3. By system:
   - **Windows:** amds → install Apple Mobile Device Support (`devices/usb-service-windows`). Missing python, pmd3,
     sidecar_deps or wintun on an installed Titan → "Reinstall Titan with the current installer." Never install
     Python or packages separately.
   - **Mac:** missing packaged parts → "Reinstall with the Titan installer." Never Homebrew Python.
   - **Linux:** use the command Systems shows for the item, or ask whoever set it up. usbmux not ok →
     `sudo systemctl restart usbmuxd.service` (`devices/phone-not-detected` step 4).
4. screenshot_daemon problems (`asset_missing` → reinstall; `restart_budget_exhausted` → collect logs before anything).
5. **You:** confirm the row is ok in a fresh report.
