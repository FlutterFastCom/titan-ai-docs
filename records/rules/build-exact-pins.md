---
id: rules/build-exact-pins
kind: rule
title: "Keep exact release and version pins from search to run"
summary: "Read for: exact release, latest release, pinned version, run settings, fixed release"
rule:
  groups: [build, run]
  when: { tools: [create_release, get_release, create_run, list_releases, get_release_run_inputs], codes: [] }
  level: text
  source: "build/4-make-it-live.md:54, build/index.md:32, tools/getting-started.md:21, tools/strategies.md:12, tools/strategies.md:14, assistant/protocol-core.md:150, goals/build-a-strategy.md:52"
---
## Do
- Keep the exact releaseId you inspected all the way from search to run.
- Use exact versions in call steps, run settings and batches.
- After a fix, create new run settings from the new release.
## Don't
- Point at the latest release or swap a newer version into a pinned release, setup or composition.
## Why
- Pins never move by themselves; switching to the latest runs something nobody checked.
