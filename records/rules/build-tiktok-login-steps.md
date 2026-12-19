---
id: rules/build-tiktok-login-steps
kind: rule
title: "TikTok login: its own sub-strategy, proven on the profile"
summary: "Read for: TikTok login, log in step, email code, login sub-strategy"
rule:
  groups: [build, accounts]
  when: { tools: [save_definition], codes: [] }
  level: text
  source: "recipes/tiktok-login.md:13-21"
---
## Do
- Keep login as its own sub-strategy so others can call it.
- Start from TikTok's first login screen.
- Prove success on the account's own profile page.
## Don't
- Log out at the end of the login strategy.
## Why
- A logged-in feed proves nothing since guests see one; an early prompt that logged out undid the login.
