---
id: rules/diagnosis-never-repeat-blind
kind: rule
title: "After an unclear phone result, look at the screen before acting"
summary: "Read for: phone action timed out, routine refused, device command rejected, did the tap work, wda_unreachable"
rule:
  groups: [diagnosis, devices]
  when: { tools: [device_action, get_device_screen, get_user_message_screenshot], codes: [fixed_flow_rejected, device_command_rejected, device_result_too_large, device_invalid_result, wda_unreachable] }
  level: text
  source: "tools/diagnose.md:11, tools/phone-control.md:10, cases/phone-readiness.md:104, cases/phone-readiness-more.md:122, cases/wda.md:172, devices/control-the-phone.md:48, devices/control-the-phone.md:60"
---
## Do
- After a timeout, refusal or unclear answer, take a fresh get_device_screen (or the step screenshot) first, then decide.
- Fix what a refused routine's cause names.
## Don't
- Repeat or resend a phone action, built-in routine, app launch or uncertain write to find out what happened.
## Why
- The action may already have happened on the phone; repeating it can tap twice, open twice or post twice.
