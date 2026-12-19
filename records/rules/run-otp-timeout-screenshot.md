---
id: rules/run-otp-timeout-screenshot
kind: rule
title: "Look at the screenshot when no login code arrived"
summary: "Read for: code never arrived, otp timeout, login link timeout"
rule:
  groups: [run, diagnosis]
  when: { tools: [get_user_message_screenshot], codes: [otp_await_timeout, login_link_await_timeout] }
  level: text
  source: "explain/codes-run-email.md:20"
---
## Do
- Look at the run's screenshot with get_user_message_screenshot to see why no code was sent, then run again.
## Why
- The screen usually shows why the app never sent the code (a wrong screen, a limit, a typo).
