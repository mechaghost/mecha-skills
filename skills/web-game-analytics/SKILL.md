---
name: web-game-analytics
description: Standardize analytics and verify actual player activity across MECHAGHOST web games. Use whenever adding or updating a public browser game, publishing a web build, adding a Ghost Dubber catalog entry, or reviewing game analytics.
---

# Web game analytics

The canonical standard and tested reference adapter are in [Ghost Dubber](https://github.com/mechaghost/ghostdubber/blob/main/docs/web-game-analytics.md) and [analytics/game-analytics.mjs](https://github.com/mechaghost/ghostdubber/blob/main/analytics/game-analytics.mjs). Read them before changing a public game. Register the game in its coverage inventory. For a Unity game, wire lifecycle events in the existing source project and browser template; do not hand-edit compiled code or duplicate builds. Existing analytics must be migrated carefully, not double-tagged.

Every publicly accessible game in the Ghost Dubber catalog, including external game domains, must use the same event contract. Do not treat a directory visit, autoplay, a game download, an engine load, or synthetic QA as a player.

## Privacy and configuration
- Use GA4 basic consent mode: no Google tag, analytics cookies, analytics requests or event queue before affirmative optional consent. Decline is equally available. Gameplay always works without consent. Privacy settings are accessible during play; revocation disables future collection, clears analytics cookies where practical, and reloads if needed. Honor Global Privacy Control, Do Not Track, and webdriver/QA opt-out. Disable ads, Google Signals, ad personalization, and user-provided data. No fingerprinting or user identifiers supplied by the app.
- Use a verified MECHAGHOST-owned GA4 web measurement ID. Do not create a second tag if a game already has one. Coordinate property/stream and consent migration, keeping existing data continuity. Never put secrets in browser bundles. Only known public routes may be reported; strip URL queries, fragments, and referrers that can contain secrets, tokens or personal information. Campaign values require a bounded, allowlisted vocabulary; never send raw arbitrary parameters, gameplay text, player names, email addresses, selfies, or payment data.
- Privacy-policy disclosures and destination verification are release gates. Existing consent choices are not automatically consent for newly added scope.

## Event contract
Every event uses stable lowercase game_id (e.g. mile-marker), platform=web, optional release_version (bounded non-sensitive value). Keep analytics events low volume, never one per frame.
- page_view: public landing or launcher page visit after consent. Not a player.
- play_click: explicit request to launch, where available. Not a player.
- game_ready: engine successfully initialized / playable UI ready. Not a player.
- game_start: actual transition from menu/tutorial/idle into interactive play, once per run; never emit on load, autoplay, preview, consent toggle or generic click.
- game_playtime: bounded active foreground gameplay duration (duration_seconds); exclude pause, hidden tabs, menus, loading, idle and QA. Emit incremental chunks at most once/minute and on normal run end. Do not backfill pre-consent play.
- game_end: actual run ends; bounded outcome enum (complete, quit, fail, restart); distinguish game completion from tabs closed.
- tutorial_begin, tutorial_complete, level_start, level_end (success): use actual game transitions only; level_name must come from fixed non-identifying level IDs.
- Optional experience_start for noninteractive simulations: real user-initiated experience, not a game_start.
For GA4 reports register game_id as an event-scoped custom dimension; core metrics by hostname, game_id and source/medium. Retain per-title launch and gameplay counts separately. Do not claim opt-in data represents total audience. See Google [basic consent mode](https://developers.google.com/tag-platform/security/guides/consent?consentmode=basic) and [games events](https://developers.google.com/analytics/devguides/collection/ga4/reference/events).

## Release gate for existing and new games
1. Inventory landing URL, actual play URL, owning source repo and production service. For Unity WebGL, put bridge in source template and gameplay instrumentation in game source, not just hand-edited output. For other engines, use the equivalent actual lifecycle hooks. Do not create extra worktrees or archive new builds.
2. Run automated tests for denied/no consent, explicit opt-in, duplicate initialization, revocation, privacy flags, and sanitization. Confirm no analytics before consent, no ad personalization, and no unrelated storage or private data leak.
3. Verify entry point with fresh profile: decline play unaffected, agree, start a real run, pause/resume, end. Inspect outgoing event name and payload with non-production/debug QA or a stub; never contaminate user-facing production metrics. Verify host and actual property receipt in GA4 DebugView/test stream; a successful HTTP response or tag presence alone is not proof of reporting.
4. Update coverage matrix with source commit, deployed release, test date and event receipt evidence; unverified stays unverified. New catalog entries require this before marketing. Preserve existing tagging and do not count directory redirects as starts.
5. Daily dashboard: per-game consented active users, game starts, playtime, return rate, source/medium, X UTM campaign conversion where available; missing data shown as unavailable rather than zero. Report game health separately.


## Verification

Review player-facing opt-in and privacy links before publishing. Test with a stub or excluded debug stream, and separately verify actual production code and GA4 receipt. Do not count QA sessions or report invented numbers. Make a narrow checkpoint in the existing checkout; don't override unrelated edits. Record coverage for each game; failure to verify is not completion.
