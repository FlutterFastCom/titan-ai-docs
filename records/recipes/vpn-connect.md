---
id: recipes/vpn-connect
kind: workflow
title: "Recipe — connect the phone's VPN to a location"
summary: "Read for: vpn, connect vpn, change location, country, expressvpn"
applies:
  app: ["expressvpn"]
tools: ["list_tools", "create_strategy", "save_definition", "create_release"]
---
# Recipe — connect the phone's VPN to a location   (PROVEN, ExpressVPN only)

One AI step with the `connect_vpn` tool (`app`, `location`): opens ExpressVPN, finds the location, connects, and
succeeds only when the app shows Protected AND the requested location. It recovers from a leftover search screen and
can switch location while connected. One connect intent, then it waits — never tap Connect repeatedly.

Needs: ExpressVPN installed and signed in on the phone (Titan does not check the subscription). Other VPN apps are not
supported by this tool. `connect_vpn` needs WDA.

## On a phone without WDA (base tools — PROVEN 2026-12-13)
One AI step with `launch_app`, `tap_by_pct`, `swipe_by_pct`, `type_text` and `take_screenshot`: open ExpressVPN,
open the location list, search the location, tap it, wait for Connected, and succeed only when the app shows
Protected AND the requested location. Proven switching London → New York on a phone without WDA (about 3.5 minutes).
A run that starts already connected to the requested location proves nothing about connecting — test from another
location.

## Ask
"Which country or city? Is ExpressVPN installed and signed in on that phone?"
