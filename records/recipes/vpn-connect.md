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

One AI step with `launch_app`, `tap_by_pct`, `swipe_by_pct`, `type_text` and `take_screenshot`: open ExpressVPN,
open the location list, search the location, tap it, wait for Connected, and succeed only when the app shows
Protected AND the requested location. Proven switching London → New York (about 3.5 minutes). One connect intent, then wait — never tap Connect
repeatedly.

Needs: ExpressVPN installed and signed in on the phone (Titan does not check the subscription).
A run that starts already connected to the requested location proves nothing about connecting — test from another
location.

## Ask
"Which country or city? Is ExpressVPN installed and signed in on that phone?"
