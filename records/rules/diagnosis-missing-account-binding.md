---
id: rules/diagnosis-missing-account-binding
kind: rule
title: "Missing account binding in a run is a Titan-side fault"
summary: "Read for: otp_missing_account_binding, login link missing account, open url missing account, login code step failed"
rule:
  groups: [diagnosis, asking]
  when: { tools: [get_user_run], codes: [otp_missing_account_binding, login_link_missing_account_binding, open_url_missing_account_binding] }
  level: text
  source: "explain/codes-run-email.md:21"
---
## Do
- Treat it as a fault on Titan's side, tell the user plainly, and offer to collect logs (devices/collect-logs).
## Why
- The run reached a login step without the account it was given, which the user's inputs cannot cause.
