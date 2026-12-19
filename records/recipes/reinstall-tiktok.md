---
id: recipes/reinstall-tiktok
kind: workflow
title: "Recipe — remove TikTok and install it again"
summary: "Read for: reinstall tiktok, fresh tiktok, uninstall, install app, clean up"
applies:
  app: ["tiktok"]
tools: ["list_tools", "create_strategy", "save_definition", "create_release"]
---
# Recipe — remove TikTok and install it again   (each part PROVEN separately)

1. **Clean up** — AI steps: sign out / remove the saved login if wanted, then the uninstall tool, then a SEPARATE
   "is the app installed?" check (the uninstall answer alone does not prove it is gone).
2. **Install** — `install_catalog_ipa` for an app in Titan's catalog; otherwise an AI step with base tools opens the
   App Store (`launch_app`), searches the app, taps Get and waits until it is installed (one install took ~13
   minutes, so give the step a long time budget). Then a separate "is the app installed?" check. An App Store
   sign-in or purchase prompt stops the step — tell the user.

Not proven: that cleanup erases every saved login from the phone's keychain or iCloud.

Test the install from a phone where the app is absent — a run on a phone that already has it proves nothing.

## Ask
"Which phone? Should saved logins be removed too? Is the phone signed into the App Store?"
