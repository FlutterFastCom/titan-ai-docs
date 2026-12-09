# Legacy guide id dispositions (records conversion)

Source: the 81 ids of `LEGACY_GUIDE_IDS` (titan-cloud-backend-rust `crates/domain/src/assistant_knowledge.rs`), converted from `crates/http-api/src/mcp/guide_pages` at be@6f0d3e82ff6e160d2e173b6b7ac79c322ac3cfd7.

This table is documentation only. The binding disposition is the `policy.kept` list of `records/assistant/protocol-core.md`, which the backend validates (rules 11-12). It lives outside `records/` on purpose: the backend treats every file under `records/` that is not `records/<section>/<slug>.md` as a malformed record and refuses the whole bundle.

Totals: 81 legacy ids · 81 kept-as (same id, same path) · 0 merged-into · 0 dropped. One new record: `assistant/protocol-core` (kind policy).

| # | legacy id | disposition | kind | note |
|---|---|---|---|---|
| 1 | `assistant/how-to-work` | kept-as `records/assistant/how-to-work.md` | workflow | body edit: dropped the sentence saying the guide ships with the Titan version on its first line (records carry no version header) |
| 2 | `build/1-content` | kept-as `records/build/1-content.md` | workflow | body byte-identical to the compiled page |
| 3 | `build/2-ai-steps` | kept-as `records/build/2-ai-steps.md` | workflow | body byte-identical to the compiled page |
| 4 | `build/3-steps` | kept-as `records/build/3-steps.md` | workflow | body byte-identical to the compiled page |
| 5 | `build/4-make-it-live` | kept-as `records/build/4-make-it-live.md` | workflow | body byte-identical to the compiled page |
| 6 | `build/5-run-it` | kept-as `records/build/5-run-it.md` | workflow | body byte-identical to the compiled page |
| 7 | `build/6-check-the-result` | kept-as `records/build/6-check-the-result.md` | workflow | body byte-identical to the compiled page |
| 8 | `build/7-improve-it` | kept-as `records/build/7-improve-it.md` | workflow | body byte-identical to the compiled page |
| 9 | `build/index` | kept-as `records/build/index.md` | workflow | body byte-identical to the compiled page |
| 10 | `cases/agent-connection` | kept-as `records/cases/agent-connection.md` | case | body byte-identical to the compiled page |
| 11 | `cases/agent-install-and-update` | kept-as `records/cases/agent-install-and-update.md` | case | body byte-identical to the compiled page |
| 12 | `cases/host-deps` | kept-as `records/cases/host-deps.md` | case | body byte-identical to the compiled page |
| 13 | `cases/index` | kept-as `records/cases/index.md` | reference | body byte-identical to the compiled page |
| 14 | `cases/pc-and-ai-client` | kept-as `records/cases/pc-and-ai-client.md` | case | body byte-identical to the compiled page |
| 15 | `cases/phone-readiness` | kept-as `records/cases/phone-readiness.md` | case | body byte-identical to the compiled page |
| 16 | `cases/phone-readiness-more` | kept-as `records/cases/phone-readiness-more.md` | case | body byte-identical to the compiled page |
| 17 | `cases/tunnel` | kept-as `records/cases/tunnel.md` | case | body byte-identical to the compiled page |
| 18 | `cases/usb-and-trust` | kept-as `records/cases/usb-and-trust.md` | case | body byte-identical to the compiled page |
| 19 | `cases/wda` | kept-as `records/cases/wda.md` | case | body byte-identical to the compiled page |
| 20 | `devices/agent-diagnostics` | kept-as `records/devices/agent-diagnostics.md` | reference | body byte-identical to the compiled page |
| 21 | `devices/agent-update` | kept-as `records/devices/agent-update.md` | case | body byte-identical to the compiled page |
| 22 | `devices/automation-bridge` | kept-as `records/devices/automation-bridge.md` | case | body byte-identical to the compiled page |
| 23 | `devices/collect-logs` | kept-as `records/devices/collect-logs.md` | workflow | body byte-identical to the compiled page |
| 24 | `devices/connect-a-phone` | kept-as `records/devices/connect-a-phone.md` | workflow | body byte-identical to the compiled page |
| 25 | `devices/control-the-phone` | kept-as `records/devices/control-the-phone.md` | workflow | body byte-identical to the compiled page |
| 26 | `devices/device-states` | kept-as `records/devices/device-states.md` | reference | body byte-identical to the compiled page |
| 27 | `devices/fix-on-the-pc` | kept-as `records/devices/fix-on-the-pc.md` | workflow | body byte-identical to the compiled page |
| 28 | `devices/host-deps` | kept-as `records/devices/host-deps.md` | case | body byte-identical to the compiled page |
| 29 | `devices/index` | kept-as `records/devices/index.md` | reference | body byte-identical to the compiled page |
| 30 | `devices/installed-apps` | kept-as `records/devices/installed-apps.md` | workflow | body byte-identical to the compiled page |
| 31 | `devices/never-do` | kept-as `records/devices/never-do.md` | reference | body byte-identical to the compiled page |
| 32 | `devices/offline-or-flapping` | kept-as `records/devices/offline-or-flapping.md` | case | body byte-identical to the compiled page |
| 33 | `devices/pasted-ai-prompt` | kept-as `records/devices/pasted-ai-prompt.md` | workflow | body byte-identical to the compiled page |
| 34 | `devices/phone-locked` | kept-as `records/devices/phone-locked.md` | case | body byte-identical to the compiled page |
| 35 | `devices/phone-not-detected` | kept-as `records/devices/phone-not-detected.md` | case | body byte-identical to the compiled page |
| 36 | `devices/tunnel-down` | kept-as `records/devices/tunnel-down.md` | case | body byte-identical to the compiled page |
| 37 | `devices/usb-service-windows` | kept-as `records/devices/usb-service-windows.md` | case | body byte-identical to the compiled page |
| 38 | `explain/codes-auth` | kept-as `records/explain/codes-auth.md` | reference | body byte-identical to the compiled page |
| 39 | `explain/codes-batch-drafts` | kept-as `records/explain/codes-batch-drafts.md` | reference | body byte-identical to the compiled page |
| 40 | `explain/codes-batch-live` | kept-as `records/explain/codes-batch-live.md` | reference | body byte-identical to the compiled page |
| 41 | `explain/codes-run-email` | kept-as `records/explain/codes-run-email.md` | reference | body byte-identical to the compiled page |
| 42 | `explain/codes-run-text-media` | kept-as `records/explain/codes-run-text-media.md` | reference | body byte-identical to the compiled page |
| 43 | `explain/codes-run-tools` | kept-as `records/explain/codes-run-tools.md` | reference | body byte-identical to the compiled page |
| 44 | `explain/concepts` | kept-as `records/explain/concepts.md` | reference | body byte-identical to the compiled page |
| 45 | `explain/device-and-app-codes` | kept-as `records/explain/device-and-app-codes.md` | reference | body byte-identical to the compiled page |
| 46 | `explain/errors` | kept-as `records/explain/errors.md` | reference | body byte-identical to the compiled page |
| 47 | `explain/settings-and-navigation` | kept-as `records/explain/settings-and-navigation.md` | reference | body byte-identical to the compiled page |
| 48 | `goals/build-a-strategy` | kept-as `records/goals/build-a-strategy.md` | workflow | body byte-identical to the compiled page |
| 49 | `goals/fix-a-failed-run` | kept-as `records/goals/fix-a-failed-run.md` | workflow | body byte-identical to the compiled page |
| 50 | `goals/post-content` | kept-as `records/goals/post-content.md` | workflow | body edit: step 1 no longer asks for a folder (owner media rule 2026-12-09) |
| 51 | `goals/run-a-strategy` | kept-as `records/goals/run-a-strategy.md` | workflow | body byte-identical to the compiled page |
| 52 | `goals/run-at-scale` | kept-as `records/goals/run-at-scale.md` | workflow | body byte-identical to the compiled page |
| 53 | `goals/share-a-strategy` | kept-as `records/goals/share-a-strategy.md` | workflow | body byte-identical to the compiled page |
| 54 | `import/accounts` | kept-as `records/import/accounts.md` | workflow | body byte-identical to the compiled page |
| 55 | `import/descriptions` | kept-as `records/import/descriptions.md` | workflow | body byte-identical to the compiled page |
| 56 | `import/import-a-file` | kept-as `records/import/import-a-file.md` | workflow | body byte-identical to the compiled page |
| 57 | `import/posts` | kept-as `records/import/posts.md` | workflow | body edit: section 1 rewritten to the owner media rule 2026-12-09 (Titan Media folder) |
| 58 | `import/prompts` | kept-as `records/import/prompts.md` | workflow | body byte-identical to the compiled page |
| 59 | `import/wifi-and-proxies` | kept-as `records/import/wifi-and-proxies.md` | workflow | body byte-identical to the compiled page |
| 60 | `now/what-to-do-now` | kept-as `records/now/what-to-do-now.md` | workflow | body byte-identical to the compiled page |
| 61 | `recipes/full-cycle` | kept-as `records/recipes/full-cycle.md` | workflow | body byte-identical to the compiled page |
| 62 | `recipes/index` | kept-as `records/recipes/index.md` | workflow | body byte-identical to the compiled page |
| 63 | `recipes/many-accounts` | kept-as `records/recipes/many-accounts.md` | workflow | body byte-identical to the compiled page |
| 64 | `recipes/network-reset` | kept-as `records/recipes/network-reset.md` | workflow | body byte-identical to the compiled page |
| 65 | `recipes/post-photos-logged-in` | kept-as `records/recipes/post-photos-logged-in.md` | workflow | body byte-identical to the compiled page |
| 66 | `recipes/reinstall-tiktok` | kept-as `records/recipes/reinstall-tiktok.md` | workflow | body byte-identical to the compiled page |
| 67 | `recipes/repeat-with-pauses` | kept-as `records/recipes/repeat-with-pauses.md` | workflow | body byte-identical to the compiled page |
| 68 | `recipes/tiktok-login` | kept-as `records/recipes/tiktok-login.md` | workflow | body byte-identical to the compiled page |
| 69 | `recipes/vpn-connect` | kept-as `records/recipes/vpn-connect.md` | workflow | body byte-identical to the compiled page |
| 70 | `reference/ui-labels-ru` | kept-as `records/reference/ui-labels-ru.md` | reference | body byte-identical to the compiled page |
| 71 | `tools/diagnose` | kept-as `records/tools/diagnose.md` | reference | body byte-identical to the compiled page |
| 72 | `tools/getting-started` | kept-as `records/tools/getting-started.md` | reference | body byte-identical to the compiled page |
| 73 | `tools/media-confirmation` | kept-as `records/tools/media-confirmation.md` | reference | body edit: owner media rule paragraph added first (2026-12-09) |
| 74 | `tools/phone-control` | kept-as `records/tools/phone-control.md` | reference | body byte-identical to the compiled page |
| 75 | `tools/queues` | kept-as `records/tools/queues.md` | reference | body byte-identical to the compiled page |
| 76 | `tools/recovery` | kept-as `records/tools/recovery.md` | reference | body byte-identical to the compiled page |
| 77 | `tools/requests-and-retries` | kept-as `records/tools/requests-and-retries.md` | reference | body byte-identical to the compiled page |
| 78 | `tools/resource-types` | kept-as `records/tools/resource-types.md` | reference | body byte-identical to the compiled page |
| 79 | `tools/run-requirements` | kept-as `records/tools/run-requirements.md` | reference | body byte-identical to the compiled page |
| 80 | `tools/strategies` | kept-as `records/tools/strategies.md` | reference | body byte-identical to the compiled page |
| 81 | `tools/strategy-review` | kept-as `records/tools/strategy-review.md` | reference | body byte-identical to the compiled page |
