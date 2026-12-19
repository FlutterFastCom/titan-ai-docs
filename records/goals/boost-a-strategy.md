---
id: goals/boost-a-strategy
kind: workflow
title: "The user asks for a faster (boosted) version of a strategy"
summary: "Read for: faster, boost, speed up, quicker version, WDA, boosted strategy"
tools: ["clone_strategy_release", "list_tools", "get_tool", "save_definition", "create_release", "get_strategy_stats"]
codes: ["strategy_boost_tool_refused"]
links: ["goals/build-a-strategy", "build/2-ai-steps", "build/7-improve-it"]
---
# A faster (boosted) version — only when the user asks

Read this page only when the user asks for a faster version. Never offer one, and never mention it otherwise: every
strategy is built from base tools first (`build/2-ai-steps`).

1. Start from a strategy whose release is proven (a finished run nobody helped) and uses base tools only. No such
   release yet: build and test the base version first (`goals/build-a-strategy`).
2. `clone_strategy_release` of that exact release. Only a clone of a proven base release may use the faster tools;
   any other new strategy refuses them (`strategy_boost_tool_refused`).
3. `list_tools` with `catalog: "boost"` lists the faster tools. Replace only the steps they speed up; keep every
   other step as it was.
4. The faster tools need a phone with the automation link (WDA) set up, and some a supervised phone. Tell the user
   this version runs only on such phones; the base version keeps working everywhere.
5. Release, test on one such phone, and compare with the base version (`get_strategy_stats`): keep it only if it is
   really faster and passes as often.
