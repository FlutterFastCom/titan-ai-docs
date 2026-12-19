---
id: rules/devices-add-phone-ask-first
kind: rule
title: "Phone not listed: check Available on this computer, ask before adding"
summary: "Read for: phone not in list, Add phone, device_candidate_unavailable, device_trust_required"
rule:
  groups: [devices, asking]
  level: text
  source: "devices/phone-not-detected.md:19, devices/phone-not-detected.md:21"
---
## Do
- Ask whether the iPhone is listed under Available on this computer in Add phone.
- Get a yes before adding it, because adding sends it for review.
- Use a join refusal's reason before cable troubleshooting or repeated Connect.
## Why
- The join refusal names the real cause, and adding a phone starts a review the user should agree to.
