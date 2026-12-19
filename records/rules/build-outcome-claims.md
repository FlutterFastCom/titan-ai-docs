---
id: rules/build-outcome-claims
kind: rule
title: "Claim exactly what a run changes when releasing"
summary: "Read for: outcome claims, create release, library claims, change claims"
rule:
  groups: [build, tags]
  when: { tools: [create_release], codes: [] }
  level: text
  source: "build/4-make-it-live.md:48, build/8-enter-the-library.md:17"
---
## Do
- Pass outcomeClaims on create_release claiming exactly what a successful run changes.
- Tag the release with the same main clause.
- Release a new version to change the claims.
## Why
- Claims are sealed, and a release without them can never enter the recommended library.
