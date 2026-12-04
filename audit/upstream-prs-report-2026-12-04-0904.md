# Upstream PRs on Lite — report 2026-12-04-0904 (UTC), addendum: #7022

Follows `audit/upstream-prs-report-2026-12-04-0756.md`. Registry: `audit/upstream-prs.md`.

## Baseline
- Branch `upstream-prs-2026-12-04`, before this run at `363009eb7`.
- Upstream `master`: `917397200095fd477a4f2a0f30f622e659645c3f` (unchanged).
- Lite `main`: `aa16ea10f2492ef9e9ad23eb186e8bded32109bd` (untouched).

## #7022 — fix(online): leave the SEF feed out of flood counting, and answer 429 and 403
- Head SHA: previously `52b582e1ff5e3788c4174188e8104f6ed88a0512` (skipped), now `75bbd2708a1b0119d2873fadacef84146af8d31c`. Upstream rebased the PR onto `master`; base is `917397200`.
- Lite commit: `c8560f3b933132a25cff676c171e956e507cbea3`
- Files changed: `class2.php`, `ehandlers/application.php`, `ehandlers/iphandler_class.php`, `ehandlers/online_class.php`, `eplugins/rss_menu/e_url.php`
- Dropped paths: `e107_plugins/_blank/e_url.php`, `e107_plugins/_blank/plugin.xml`, `e107_tests/tests/acceptance/FloodBanCest.php`, `e107_tests/tests/unit/e_urlTest.php`
- Markers added (18): `class2.php:1777`, `ehandlers/application.php:35`, `ehandlers/application.php:132`, `ehandlers/application.php:153`, `ehandlers/application.php:156`, `ehandlers/application.php:160`, `ehandlers/application.php:227`, `ehandlers/application.php:243`, `ehandlers/application.php:316`, `ehandlers/application.php:329`, `ehandlers/iphandler_class.php:396`, `ehandlers/iphandler_class.php:404`, `ehandlers/iphandler_class.php:438`, `ehandlers/iphandler_class.php:446`, `ehandlers/online_class.php:320`, `ehandlers/online_class.php:326`, `eplugins/rss_menu/e_url.php:25`, `eplugins/rss_menu/e_url.php:34`
- STOP: none. All five files applied cleanly on top of #7016, #6976 and #7035 (shared files `class2.php`, `ehandlers/application.php`). No existing Lite marker is touched; the #6976 markers in `application.php` are intact.
- Order: applied as the last PR commit, not at position 8 of the plan (accepted, no history rewrite).
- `php -l`: no syntax errors in the five files (PHP 8.3.6).
- Database: none. `rss_menu/plugin.xml` is not part of the new head.

## Test notes
- A flood warning / flood ban should answer with HTTP 429, a banned IP with 403.
- SEF feed addresses (`feed/…/rss`, `feed/…/atom`) must not count into the online/flood table (`noOnline`).
- SEF addresses with a query string must still resolve (path-only retry from upstream #7026 is kept).

## Markers

| Variant | php/js/css before → after | xml before → after |
|---|---|---|
| `LITE MODIFICATION` | 163 → 181 | 5 → 5 |
| `LITE FEATURE` | 3 → 3 | 0 → 0 |
| `LITE-SKIP` | 86 → 86 | 0 → 0 |

Added: 18 × `upstream PR #7022 (pending merge)`. Removed: none.

## Checks
- `git status` clean, no `.rej` / `.orig`. No amend, no force-push, nothing pushed to `main`.
- All eleven PRs are now on the branch with status `testing`.
