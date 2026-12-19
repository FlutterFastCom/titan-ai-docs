---
id: rules/accounts-signin-via-strategy
kind: rule
title: "Sign in only through a sign-in strategy"
summary: "Read for: sign in, log in, password, CAPTCHA"
rule:
  groups: [accounts, secrets]
  when: { tools: [device_action], codes: [] }
  level: text
  source: "assistant/how-to-work.md:57, devices/control-the-phone.md:71"
---
## Do
- Sign in only through a sign-in strategy that uses the saved account.
- With no such strategy, build one, or have the user sign in once on the phone before the run.
- Leave any CAPTCHA to the user.
## Don't
- Let a password enter the chat.
- Type a password on the phone by hand.
## Why
- A password in chat is exposed; the saved account keeps it out of the conversation.
