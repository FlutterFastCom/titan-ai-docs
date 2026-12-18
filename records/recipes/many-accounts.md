---
id: recipes/many-accounts
kind: workflow
title: "Recipe — post from many accounts"
summary: "Read for: many accounts, rotate accounts, each account posts, campaign, all my accounts"
tools: ["preview_queue", "create_and_start_queue"]
links: ["goals/run-at-scale", "recipes/reinstall-tiktok", "recipes/tiktok-login"]
---
# Recipe — post from many accounts   (PROVEN per run: the full cycle ran green on 2 different accounts, 2026-10-24; a long batch has no recorded green yet)

Shape: a strategy whose account (and post) is an input, run as a batch where each run gets the next account
(`goals/run-at-scale`: `driver` = one run per account; `cycle` = rotate a list). The account driver must use saved resource values; `cycle` rotates a secondary input across runs and does not set the run count, which comes from the one required `driver`. On one phone, every run must log in
first (`recipes/tiktok-login`) and should clean up after (`recipes/reinstall-tiktok`) — otherwise every post comes
from whichever account was already logged in.

Run one single test run first, then the batch; check each post landed on the right account.

## Ask
"Which accounts? One post each, or several? Same post for all or different ones?" A batch has no pause between runs and no stop after a
failure (`goals/run-at-scale`); never offer either.
