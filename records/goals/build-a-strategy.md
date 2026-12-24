---
id: goals/build-a-strategy
kind: workflow
title: "The user wants a new strategy"
summary: "Read for: create strategy, build automation, make my phone do, new strategy, improve strategy"
tools: ["check_plan", "find_recommended_strategies", "find_strategies", "get_release", "get_strategy_run_readiness", "create_strategy", "get_strategy_stats"]
codes: ["strategy_authoring_disabled", "strategy_plan_code_required", "strategy_plan_code_mismatch", "strategy_plan_steps_mismatch"]
links: ["build/7-improve-it", "build/index", "build/2-ai-steps", "build/tag-a-strategy", "recipes/index", "goals/run-a-strategy", "build/8-enter-the-library"]
---
# The user wants a new strategy

Do NOT start by explaining how strategies work. Find out what they want the phone to do, look for what already
exists, propose, build only what is missing.

## 1. Ask (one message, at most 3 questions, each with a default)
- "What should happen on the phone, step by step, in your words?" (the only required question)
- "Which app and which accounts?" — default: TikTok, their saved accounts.
- "Once, or repeated? How many times, how long between?" — default: once.
- "On one phone or several at the same time?" — default: one, then scale up.
Ask follow-ups only for what the chosen design needs.

Before building anything, write the plan (`reference/plan-schema`): main job · done when (what is true at the end) ·
start state · inputs with defaults · parts (each an existing strategy and release you reuse, or a new part with when it
is done) · up to 3 questions. Send it to `check_plan`: Titan searches for you and lists the closest strategies; reuse
each or name it as rejected with why. When it is ready, show the user the plan and your questions in one message and
end your reply. After they answer, check again and create with the same `plan` and its `planCode`. Reuse first; the
new, unique part goes last.

## 2. Search before you build (always, before any recipe or step)
Strategies already in Titan — yours, shared with the user, and public ones — are the first choice. Search them:
1. The whole job, two searches: (a) by tags — `find_strategies({query:{service:"<app or iphone>",
   action:"<action>", surface:"<surface>", size:15}})`, the same words as tags (`get_tag_vocabulary`, `build/tag-a-strategy`), matched
   within one outcome; (b) by words, with NO `app` filter — `find_strategies({query:{q:"<the app and the result in plain words>",
   size:15}})`. Do both: many older strategies have no outcome tags yet and only (b) finds them; the `app` and
   `language` filters match tagged strategies only, so they would hide them. Each takes ONE value here; several at once,
   comma-separated ("TikTok,Instagram"), work only in `list_user_strategies`. Nothing fits?
   Drop one filter and search again.
2. Each big part of the job the whole-job search did not cover (log in, get the media onto the phone, post): one
   search per part, same way.
3. Check each candidate on its EXACT release (the `releaseId` the search returned): `get_release` (what it does,
   its inputs, what it needs on the phone) and `get_strategy_run_readiness` for the user's phone. A candidate that
   needs WDA does not fit a new strategy. Read its steps before you judge: `get_strategy_overview` shows
   each step's card (what it looks at, what it may do, when it is done) and its prompt. Judge fit by what those
   steps really do, step by step: the whole job, or one part you can call as a sub-step. Not by its numbers. A
   candidate that is also in the recommended library (`find_recommended_strategies`, same filters, optional) is
   proven: prefer it when it fits equally well. Run counts in `facts` (how often it ran, how often it succeeded) are a side signal only:
   more runs means more use, and failures are often bugs since fixed. Never drop a candidate for few runs or a low
   success count. `facts` counts every user's finished runs of the last 30 days (totals only); `sufficient:false`
   with no numbers means fewer than 5 runs: too few to say, not broken. A run someone helped by hand never counts as
   passed. Search already lists equal matches by passed runs of the last 30 days, then by the shorter run. For a closer
   look, `get_strategy_stats` (`by`: release, model or app-variant) gives totals, which release is proven and which
   models ran it; tell the user totals only, never another user's run details. Test strategies are hidden unless you ask (`includeTest: true`); prefer a real strategy. Read the top 5 or so hits this way, pick the best fit and use
   it. A failed run is part of experimenting: say what failed, then fix it or try the next candidate.
4. Decide, in this order: a candidate does the whole job → run it (`goals/run-a-strategy`) instead of building.
   Candidates do parts → build a new strategy that CALLS them by exact `strategyId` + `strategyVersionId` and build
   only the missing parts. The user's own strategy is close → improve it (`build/7-improve-it`). Nothing fits →
   design from `recipes/index`.
Keep the exact `releaseId` of what you chose all the way to the run; never switch to "the newest release" later.

**Fully automatic, always.** A strategy never waits for a person to do anything on the phone. A step that needs a
person (finish signing in, approve a prompt, type a code by hand) is a bug: fix it so the step does it itself, or cut
the step. Signing in: build or reuse a log-in part only when it signs in fully on its own (saved account plus an
email-code rule, like the TikTok log-in strategy); otherwise the strategy assumes the app is already signed in and its
description says so. When a step meets something it cannot do alone (a password prompt, a payment sheet), it stops
with a failure that names it, never waits. Found such a step in an existing strategy? Report it as a bug
(`build/7-improve-it`).

**Build by hand, prove alone.** Your goal is a strategy that runs fully on its own; a half-manual one is broken.
1. Explore: tap through the app yourself, look and note the path, or let the user show it (a screen recording or
   screenshots of doing it once by hand). That is how you learn what the steps must do.
2. Set up: before a run, put the phone in the start state the strategy expects and its description names (signed in
   with the saved account's credentials, the app on its home screen).
3. Run: once it plays, nothing touches the phone but the strategy. A step you or a person had to help is a FAILED
   step, even if the result appeared.
4. Fix the steps and run again, until one run finishes alone. Only then say it works.

**Call, never copy.** A strategy is a function. Reuse means a `call` step to the exact released version
(`build/3-steps`), never copying its steps or prompts into yours: a copy drifts when the original is fixed. The
original can't be called (`strategy_not_reusable`)? Build that part once, your own, and call it from then on.

**Inputs, never baked-in values.** Anything that changes between runs (a search word, a VPN country, an account, a
file, a comment text, a time) is an input the step reads, not a value written into its prompt or its name. Test
values go in the run's inputs. Before saving, `preview_definition` (same body as the save, saves nothing) shows a
copied step and every `prompt_fixed_value` warning; the save returns the same warnings. Turn each flagged value into
an input, or keep it only if it never changes (a button label, an app name). A strategy made only to test something
gets `isTest: true` (on create, or in the metadata update): it is hidden from search, never enters the library and
no other strategy can call it.

## 3. Propose
Say it in 2–4 plain lines, naming what you reuse and what you build: "TikTok posting already exists — I'll use it.
For Instagram I'll reuse the Photos step and build the missing part: posting from Instagram's editor. Sound right?"
If the design you build from is UNPROVEN, say so plainly: "This combination hasn't been tested end to end yet — I'll
test it on one phone first."
After the test passes, an install or uninstall strategy goes into the recommended library (`build/8-enter-the-library`); nothing else is submitted.

## 4. Build, test, report
`build/index` step by step, silently, with base phone tools first (`build/2-ai-steps`). Test on ONE phone; when
the test fails, fix it and test again until it passes (`build/7-improve-it`). Report what worked in plain words,
then offer the next step ("Run it on all 4 phones?").

Building refused with `strategy_authoring_disabled`: "Your account isn't allowed to build strategies — an
administrator has to turn that on. Meanwhile I can run strategies shared with you."
