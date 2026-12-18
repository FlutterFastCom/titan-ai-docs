---
id: recipes/network-reset
kind: workflow
title: "Recipe — reset the phone's network settings"
summary: "Read for: reset network, new ip, reset network settings, airplane, fresh connection"
tools: ["list_tools", "create_strategy", "save_definition", "create_release"]
---
# Recipe — reset the phone's network settings   (PROVEN)

One AI step with the `reset_network_settings` tool: it navigates, confirms, and waits for the phone to be usable again
(about 2 minutes offline in the recorded run). Mark the step `irreversible`.

Needs: a supervised iPhone with WDA, set to English, awake and unlocked at the start (it does not unlock a locked
phone).

On a supervised phone without WDA: an AI step with base tools can tap through Settings → General → Transfer or Reset
→ Reset → Reset Network Settings and declare the reset as a phone effect. It still needs a supervised phone. NOT
proven yet — test it on one phone first (a builder note; never tell the user "not proven").
Success means the reset was confirmed and the phone came back — it does not independently prove the network data was
erased. Repeating resets many times in a row is not proven.

This is NOT the same as toggling airplane mode, restarting the phone, or changing an eSIM. If the user says "new IP"
or "restart the eSIM", ask which of those they actually mean.

## Ask
"Which phone? Reset once before the rest, or between every round?"
