---
name: web-game-analytics
description: Standardize analytics and verify actual player activity across MECHAGHOST web games. Use when adding or updating a public browser game, publishing its web build, adding a Ghost Dubber catalog entry, or reviewing game analytics.
---

# Web game analytics

Read the [canonical event contract and release gate](https://github.com/mechaghost/ghostdubber/blob/main/docs/web-game-analytics.md), [coverage matrix](https://github.com/mechaghost/ghostdubber/blob/main/docs/web-game-analytics-coverage.md), and [tested adapter](https://github.com/mechaghost/ghostdubber/blob/main/analytics/game-analytics.mjs) before changing a public game. If those files are not reachable, do not improvise production tracking.

- Add or update the title's coverage row. Confirm the source and actual production play route, the publisher-owned measurement destination and current consent state. Never double-tag an existing game.
- Optional analytics starts off; no requests or cookies before opt-in. Honor GPC, DNT and QA exclusion, permit withdrawal, use static sanitized identifiers and no personal data. Do not change native app ads or privacy as part of a web-only task.
- A directory click, page view, preview or engine ready event is not gameplay. Game starts and playtime must be emitted from genuine game lifecycle transitions, not guessed from generic browser activity. Use the source template/bridge instead of manually editing generated builds. For spectator-only experiences use the experience event contract.
- Preserve the existing checkout, active work and one-current-build workflow. No extra branches or worktrees. Verify with stub/excluded debug data and actual entry point; verify release and GA4 receipt separately.
- Record source/deployment commit, tests, privacy evidence, date and receipt status. Missing coverage is unavailable, not zero players. Compare opt-in audience only and report gameplay and traffic separately.
