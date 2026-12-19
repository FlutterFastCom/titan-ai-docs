---
id: rules/build-reinstall-checks
kind: rule
title: "Reinstall recipe: check installed after each part"
summary: "Read for: reinstall app, uninstall app, install app, App Store prompt"
rule:
  groups: [build, devices]
  level: text
  source: "recipes/reinstall-tiktok.md:12-23"
---
## Do
- Follow uninstall and install each with a separate is-it-installed check.
- Give the install step a long time budget.
- When an App Store sign-in or purchase prompt stops the step, tell the user.
- Test the no-WDA install from a phone where the app is absent.
## Why
- The uninstall answer alone does not prove the app is gone, and one install took about 13 minutes.
