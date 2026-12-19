---
id: rules/asking-user-only-steps
kind: rule
title: "The only device steps that are the user's"
summary: "Read for: device fix needs the user, plug in the phone, unlock, tap Trust, approve admin prompt"
rule:
  groups: [asking, devices]
  level: text
  source: "devices/fix-on-the-pc.md:17, devices/index.md:14, cases/phone-readiness.md:95, cases/phone-readiness-more.md:96, cases/phone-readiness-more.md:76, cases/phone-readiness-more.md:105"
---
## Do
- Ask the user only for a step on the phone: plug in, unlock, type the passcode on the phone, tap Trust, turn on Developer Mode.
- Ask the user only to approve an administrator or password prompt, decide on money or something irreversible, or agree to interrupt running work.
- Ask the user to quit the PC Agent from the tray only when F8 is unavailable.
## Why
- Everything else you can do yourself; handing it back slows the user down.
