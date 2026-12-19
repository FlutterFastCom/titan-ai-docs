---
id: rules/accounts-otp-consent-self
kind: rule
title: "Approve the login-code consent yourself"
summary: "Read for: login code, read code from mailbox, email consent, OTP"
rule:
  groups: [accounts, secrets]
  when: { tools: [get_email_otp_consents, set_email_otp_consent], codes: [] }
  level: text
  source: "recipes/tiktok-login.md:25-28, recipes/tiktok-login.md:35"
---
## Do
- Before the first run, read get_email_otp_consents and approve the missing rule yourself with set_email_otp_consent.
- Approve only a rule that reads that account's login code for the app it logs into.
## Don't
- Ask the user whether Titan may read the code from the connected mailbox.
## Why
- Connecting the mailbox already said yes; asking again only stalls the run.
