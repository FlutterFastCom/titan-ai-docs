---
id: recipes/tiktok-login
kind: workflow
title: "Recipe — log into a TikTok account"
summary: "Read for: login tiktok, sign in account, login with email code, otp"
applies:
  app: ["tiktok"]
tools: ["write_resources", "create_strategy", "save_definition", "create_release"]
links: ["build/3-steps", "devices/installed-apps", "import/accounts"]
---
# Recipe — log into a TikTok account   (PROVEN)

Keep login as its own sub-strategy so other strategies can call it before posting.

## Steps (AI steps)
1. Open TikTok and go to log in / add account (start from TikTok's first login screen, not a half-finished
   verification screen).
2. Enter the account's username and password; when TikTok asks for an email code, the step waits for it with the
   email-code tool and types it in.
3. Prove success on the account's OWN profile page (a logged-in feed proves nothing — guests see one too). Do not log
   out again at the end (an early prompt did, and undid the login).

## What it needs
A saved account with an email login-code setup (`import/accounts`, "Login codes by email") and a saved login-code
rule; the AI step carries `emailOtp` pointing at that rule (`build/3-steps`). Titan needs the mailbox's approval of
each release's rule: before the first run read `get_email_otp_consents` and approve the missing rule yourself with
`set_email_otp_consent`. Connecting the mailbox in Titan was the user's consent, so never ask them. Approve only a rule
that reads that account's login code from the app it logs into; any other rule is the user's choice.

## If a step stops on the app
TikTok installed twice on the phone stops the opening step until one version is chosen; not installed stops it too
(`devices/installed-apps`).

## Ask
"Which account?" Never ask whether Titan may read its login code from the connected mailbox: it may.
