---
id: devices/automation-bridge
kind: case
title: "The automation link on the phone is not ready"
summary: "Read for: wda, automation bridge, wrong version, not signed, verification failed, cannot control phone"
tools: ["device_detail", "list_agent_diagnostics", "get_host_deps"]
links: ["cases/wda", "devices/agent-diagnostics", "devices/collect-logs", "devices/fix-on-the-pc", "devices/offline-or-flapping", "devices/phone-locked", "devices/phone-not-detected", "devices/tunnel-down"]
outcome: procedure
first_step: "Call device_detail: USB, trust, tunnel, developer disk and Developer Mode must be fine first. If the tunnel isn't ready, the link can't start: fix devices/tunnel-down first yourself."
---
# The automation link on the phone is not ready

**Words:** to the user always say "the automation link on the phone", in their language. Never write "WDA" to them, not
even in brackets after it. The one exception is the card's label **WDA app**, when you send the user to that card.

First ask whether the link is needed at all. On iOS 18 and later Titan controls the phone without it, and most
strategies need none: `get_strategy_run_readiness` says per phone whether the user's strategy can start. If it can,
the link not being ready is not a problem — say nothing about it and run. Set it up only when the user's strategy or an
iPhone below iOS 18 needs it.

You see: the automation bridge not ready, failed, wrong_version, not_signed, or the web app says "WDA isn’t working."
You read it and fix what you can yourself; the shared rules F1–F8 are in
`devices/fix-on-the-pc`. The user is asked only for the phone steps and the one request below.

1. **You:** `device_detail` — USB, trust, tunnel, developer disk and Developer Mode must be fine first. If the tunnel
   isn't ready, the link can't start: fix `devices/tunnel-down` first yourself.
2. **You keep the agent running:** read `get_host_deps` and the agent process (F7); not running → start it
   (`devices/offline-or-flapping`, one copy only). **User:** "Keep the phone plugged in, unlocked and awake while it
   sets up the automation link." Titan installs and starts it by itself; after a failure it tries again by itself,
   usually within seconds; ten minutes is the cap for a signing failure, and assignment rate limiting can defer another
   fetch for up to one hour. An upgrade collision can trigger one automatic uninstall and retry of the same verified
   build; let that attempt finish before you call the replacement failed.
3. No build assigned (**WDA app** on the phone's page says **Not assigned**, or the web app says
   "This phone isn’t set up yet." / "Request setup, or contact support if you already did."). `device_detail` returns the assignment and the
   device status; the web card reads the setup request's status and phase separately and shows those before the
   assignment badge. Setup not requested yet: the user starts it, only after their yes —
   "Open the phone in **Devices**, tab **Phone status**, card **WDA app**, and press **Request setup**." First
   say that this sends the phone to a Titan manager for review and that the request cannot be taken back in the app
   (removing the phone does not stop it), and get a yes. No such button but setup steps on the card: the setup was
   already requested. Manager approval usually takes up to 24 hours and the registration with Apple usually 12–72
   hours. Waiting for the manager or Apple is not a fault and nothing needs repair. Once Titan installs the app on the
   phone, the user keeps the phone plugged in and you keep the PC Agent running; the user does what the card asks
   (Trust, Developer Mode). **Declined** or **Setup failed** → the user contacts Titan support. "Phone limit reached"
   → the user changes the plan or removes a phone.
4. `wrong_version` after an install means Titan installed it but could not confirm the app afterwards — not proof of a
   wrong number. `not_signed` also appears when trust isn't ready. Neither is a reason to reinstall anything by hand.
5. A build is assigned and it is still not ready after a few minutes: read `list_agent_diagnostics` for that phone. The
   codes (`wda_install_failed`, `wda_proxy_timeout`, `wda_proxy_rejected`) name the phase that
   failed. First route the `wda` values `build_missing`, `download_access_expired`, `download_unavailable` and
   `download_timed_out` to `cases/wda` (WDA03–WDA05): they are not a missing phone prerequisite. Usually a prerequisite is missing: fix it per its page — USB (`devices/phone-not-detected`), the tunnel (`devices/tunnel-down`), the screen
   (`devices/phone-locked`); Trust and Developer Mode are the user's touches on the phone. The exception is `wda_install_failed` with cause `verification_failed` at stage `wda_install`: the assigned download failed its integrity check even though the phone's prerequisites may be ready. Each code and cause is in
   `devices/agent-diagnostics`. Two failed rounds: the Desktop zip (`devices/collect-logs`).

Never suggest installing an app file by hand (no manual IPA), erasing the phone, or re-pairing to fix this.
