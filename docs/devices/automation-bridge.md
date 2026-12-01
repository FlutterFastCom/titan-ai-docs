---
id: devices/automation-bridge
audience: both
intents: [wda, automation bridge, wrong version, not signed, verification failed, cannot control phone]
tools: [device_detail]
---
# The automation link (WDA) is not ready

You see: the automation bridge not ready, failed, wrong_version, not_signed, or the web app says "WDA isn’t working."
Say "the automation link on the phone".

1. **You:** `device_detail` — USB, trust, tunnel, developer disk and Developer Mode must be fine first. If the tunnel
   isn't ready, the link can't start: fix `devices/tunnel-down` first.
2. **User:** "Keep the phone plugged in, unlocked and awake, and leave the PC Agent running while it sets up the
   automation link." Titan installs and starts it by itself; after a failure it tries again by itself, usually within
   seconds, at most ten minutes later.
3. No build assigned (**WDA app** on the phone's page says **Not assigned**, or the web app says
   "This phone isn’t set up yet." / "Request setup, or contact support if you already did."). The user starts the
   setup: "Open the phone in **Devices**, tab **Phone status**, card **WDA app**, and press **Request setup**." First
   say that this sends the phone to a Titan manager for review and that the request cannot be taken back in the app
   (removing the phone does not stop it), and get a yes. No such button but setup steps on the card: the setup was
   already requested. Manager approval usually takes up to 24 hours and the registration with Apple usually 12–72
   hours. Waiting there is not a fault and nothing needs repair. Once Titan installs the app on the phone, the user
   keeps the phone plugged in and the PC Agent open, and does what the card asks (Trust, Developer Mode). **Declined** or
   **Setup failed** → the user contacts Titan support. "Phone limit reached" → the user changes the plan or removes a phone.
4. `wrong_version` after an install means Titan installed it but could not confirm the app afterwards — not proof of a
   wrong number. `not_signed` also appears when trust isn't ready. Neither is a reason to reinstall anything by hand.
5. A build is assigned and it is still not ready after a few minutes: `devices/collect-logs`.

Never suggest installing an app file by hand, erasing the phone, or re-pairing to fix this.
