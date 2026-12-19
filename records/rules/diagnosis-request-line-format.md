---
id: rules/diagnosis-request-line-format
kind: rule
title: "Write the collector's request line safely and completely"
summary: "Read for: request line, collector request, failed run ids, what to tell the manager"
rule:
  groups: [diagnosis, secrets]
  level: text
  source: "devices/collect-logs.md:62, devices/collect-logs.md:64, devices/collect-logs.md:66"
---
## Do
- In <request>, list every failed run the zip covers as its id plus its time with time zone, separated by ', ' or '; '.
- Add what is wrong and what you tried, and the manager's words verbatim when they asked for something.
## Don't
- Join run ids with _ or other characters.
- Put passwords, codes, tokens, double quotes or backslashes in the request.
## Why
- The collector's scrub redacts long joined strings, and the request is read by a person, so secrets must never be in it.
