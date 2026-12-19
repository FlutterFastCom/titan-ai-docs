---
id: rules/accounts-invalid-binding-consent
kind: rule
title: "Find why an account binding was refused"
summary: "Read for: invalid binding, run refused, mailbox, consent"
rule:
  groups: [accounts, run]
  when: { tools: [get_email_otp_consents, set_email_otp_consent, list_resources], codes: [invalid_resource_binding] }
  level: refuse
  source: "explain/errors.md:34"
---
## Do
- Check in turn: a wrong pick, an unusable inbox (a password-only Gmail, Outlook or Yahoo inbox), a missing mailbox approval.
- Approve the email-code consent yourself only for a rule reading that account's login code for the app it logs into.
## Don't
- Approve any other consent rule; that choice is the user's.
## Why
- Gmail, Outlook and Yahoo work only through OAuth, so a password-only inbox is refused on every run.
