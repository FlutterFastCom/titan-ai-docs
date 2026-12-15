---
id: goals/post-content
kind: workflow
title: "The user wants to post content"
summary: "Read for: post photos, upload video, publish on tiktok, post my content, carousel"
tools: ["find_strategies", "get_release", "get_media_library", "list_resources", "write_resources"]
links: ["goals/run-a-strategy", "import/posts", "recipes/post-photos-logged-in"]
---
# The user wants to post content

1. Ask: "Which photos or videos? Which account? What caption? Public or private?" Defaults:
   their saved account, private for a first test.
2. Get the media into Titan and save the post: `import/posts`.
3. A posting strategy available? `find_strategies({query:{service:"<app>", action:"publish", surface:"post", size:15}})` (surface `reel`, `short` or `story` when that is what they post) and, because older strategies may have no outcome tags yet, `find_strategies({query:{q:"post <app>", size:15}})` (no `app` filter: it matches tagged apps only) — it covers the user's
   own, shared and public strategies; check the hit on its exact `releaseId` (`get_release`) and keep that release
   → `goals/run-a-strategy`. None and the user can build → `goals/build-a-strategy`. None and they can't build →
   "There's no posting strategy for this yet — someone who builds strategies needs to share one with you."
4. Post privately first (Only me) and check it on the account; once that passed, post publicly without asking
   (`goals/run-a-strategy` step 5). After: report what you verified ("The post is on the account's profile, 3
   photos, private").

Builder notes (internal; never tell a customer running a ready strategy it is "not proven" — judge by its recent runs). Proven today: a private carousel of 3 photos from an account already logged in on the phone (1–9 photos are
allowed, but other counts and public posts are not proven yet). Text placed on
photos is not proven yet; posting account after account ran green per run (2026-10-24).
