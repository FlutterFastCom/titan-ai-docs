---
id: rules/build-recommended-models-from-runs
kind: rule
title: "Recommend only models that really ran the strategy"
summary: "Read for: recommended models, recommendedModels, which model, runner model"
rule:
  groups: [models, build]
  when: { tools: [update_strategy_metadata, get_strategy_stats], codes: [] }
  level: text
  source: "build/4-make-it-live.md (recommendedModels), owner decision 2026-12-17"
---
## Do
- Take recommendedModels from get_strategy_stats by model, from passed runs, at most 5.
## Don't
- Recommend a model nobody ran the strategy with.
## Why
- Other users pick a runner model from this list; a guess sends them to a model that may fail.
