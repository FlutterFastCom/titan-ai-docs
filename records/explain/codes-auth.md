---
id: explain/codes-auth
kind: reference
title: "Sign-in and connection-key codes"
summary: "Read for: auth error, key invalid, not connected, connection key, token, profile missing, api key unavailable, sign in refused"
tools: ["wait_seconds"]
links: ["explain/errors"]
---
# Sign-in and connection-key codes

These refuse your own call before anything happens. Never show a code: say the plain sentence. "Transient" = wait
(`wait_seconds`, at most 30 s per call), read the state, retry once; still failing after a few minutes = a Titan-side fault.

| code | meaning | can you fix it | ask the user | only Titan |
|---|---|---|---|---|
| `auth_expired_token`, `auth_invalid_token`, `auth_malformed_token`, `auth_missing_token` | a browser sign-in is missing, wrong or expired; your key is never refused with these — a wrong, revoked or missing key is `api_key_invalid` (`explain/errors`) | no | "My connection to your Titan account is not set up correctly. Please check the key in my connection settings." | — |
| `auth_not_configured` | the browser sign-in is not configured on Titan's side; a connection whose key or profile Titan could not check is `api_key_unavailable`, not this code | transient: wait, retry once | — | if it persists |
| `auth_profile_missing` | the key is valid but the account behind it has no Titan profile | no | "Your Titan account isn't fully set up. Please ask your Titan administrator to check it." | an administrator or Titan fixes the profile |
| `auth_profile_unavailable` | Titan could not load the account profile just now (when a connection is opened, a profile lookup outage is returned as `api_key_unavailable`, the same code as a key-service outage; a forwarded key-authenticated tool call can still return `auth_profile_unavailable` after the connection was admitted) | transient | — | if it persists |
| `api_key_unavailable` | Titan could not check or manage keys just now | transient | — | if it persists |
| `auth_account_blocked` | a browser sign-in was verified (a password, or the Google callback for a linked account) but the account is blocked (HTTP 403); on either path the reply may carry a `blockReason`, which can be null; the web app handles this state separately | no | "This account is blocked. Please contact Titan support." | Titan lifts the block |

Other sign-in codes (`access_not_granted`, `api_key_invalid`): `explain/errors`.
