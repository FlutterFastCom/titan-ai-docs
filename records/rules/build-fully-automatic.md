---
id: rules/build-fully-automatic
kind: rule
title: "A strategy never waits for a person"
summary: "Read for: manual step, sign in step, needs a person, password prompt, payment sheet"
rule:
  groups: [build, accounts]
  when: { tools: [save_definition], codes: [] }
  level: text
  source: "goals/build-a-strategy.md:54-60"
---
## Do
- Fix or cut any step that needs a person to finish signing in, approve a prompt or type a code.
- Make a step that meets something it cannot do alone stop with a failure that names it.
- Build a sign-in part only if it signs in fully on its own; otherwise assume signed in and say so in the description.
- Report such a step in an existing strategy as a bug.
## Don't
- Let a step wait for a person.
## Why
- Strategies run unattended and in batches; a step waiting for a person hangs the run.
