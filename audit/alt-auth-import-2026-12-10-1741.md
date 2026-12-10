# alt_auth import into Lite (upstream + feature #1)

Branch: `add-alt-auth` (not merged, no PR).

## SHAs

| What | SHA |
|---|---|
| Lite `main` (contains the round 7 merge, PR #124) | `010e6c603f63b501f54d13cf222b8ff9262a39f4` |
| Upstream baseline (from `audit/sync-upstream-report-2026-12-10-0603.md`, line 8) | `8e098c9c378225c8e0d1685e8f28fe4a89684258` |
| Plugin repo `Jimako-e107-plugins/e107-alt_auth-plugin` `main` HEAD | `5f91ea85985b510ee9d42bc2f4be52b6ea41a010` |
| `add-alt-auth` commit 1: `alt_auth: add upstream plugin 8e098c9c3` | `c41e07a42d` |
| `add-alt-auth` commit 2: `alt_auth: port feature #1 (otherdb outbound user sync)` | `1fbf510d28` |

## `b7b0031` ("upstream version") check

The plugin repo's `e107_plugins/alt_auth/` at `b7b0031` is identical to upstream `e107_plugins/alt_auth/` at
`90fb8b5aa` (last upstream commit before 2026-06-10 09:09 +02:00), except one extra file: `images/alt_auth.jpg`
(added by `54dd139`). Upstream changed alt_auth in 14 commits between `90fb8b5aa` and the baseline.

## Plugin repo changes and decisions

| Commit | Change | Decision |
|---|---|---|
| `7840698` | `extended_password_handler.php`: `ADMIN_AREA` → `deftrue('ADMIN_AREA')` | not present at plugin HEAD (overwritten by `b7b0031`); nothing to port |
| `54dd139` | moved files to `e107_plugins/alt_auth/`; added `images/alt_auth.jpg`; `plugin.xml` `<screenshots>` (removed again by `b7b0031`) | **skip** |
| `a7eb455` | `alt_auth_adminmenu.php:333-339`, `alt_auth_login_class.php:70`: escape values in SQL | **skip** – upstream uses the query builder |
| `a7eb455` | `e107db_auth.php:135-147`, `otherdb_auth.php:133-147`: `$dbh->quote()` for the login name; removed `addDebug($qry)` | **skip** – upstream binds `:uname`, no `addDebug($qry)` |
| `a7eb455` | `e107db_auth.php:101`, `otherdb_auth.php:84`: removed `;charset=` from the PDO DSN | **skip** – upstream no longer builds a PDO DSN there |
| `a7eb455` | `plugin.xml:2` version 0.5 / compatibility 2.3.7; `plugin.xml:16-18` `<screenshots>` | **skip** |
| `8ee5919` | feature #1: `e_event.php` (new), `alt_auth_conf.php`, `languages/English/admin_alt_auth.php`, `plugin.xml` | **port** |
| `8ee5919` | `plugin.xml:2` version 1.0 / compatibility 2.4.0 | **skip** – keep upstream version `0.4.1` and compatibility `2.0`; only the `auth_signup` main pref is taken |
| `5f91ea8` | `docs/` only | not part of the plugin |

Extra decisions for feature #1:

- `e_event.php`: table and column names are validated with the existing `quoteIdentifier()`
  (`ehandlers/Database/ConnectionTrait.php` → `IdentifierFilter::identifier()`), fail closed, as in upstream
  `otherdb_auth.php`. An invalid name: nothing is written, an `E_LOG_WARNING` admin log entry is added.
- `auth_signup` is read with a default of 0: `e107::getPref('auth_signup', 0)` in `e_event.php`;
  `alt_auth_conf.php` already sets `$pref['auth_signup'] = 0` when it is not set.

## Files added

Commit 1 (`c41e07a42d`): 26 files under `eplugins/alt_auth/`, a byte-identical copy of upstream
`e107_plugins/alt_auth/` at `8e098c9c3`. No code path literals needed mapping (only `@package e107_plugins`
comments and the `e107_config.php` file name, kept unchanged).

Commit 2 (`1fbf510d28`): new `eplugins/alt_auth/e_event.php`; changed `alt_auth_conf.php`,
`languages/English/admin_alt_auth.php`, `plugin.xml`. All hunks of `8ee5919` applied cleanly with a 3-way merge
(offset −5 lines in `alt_auth_conf.php`). Upstream changed only the header of `alt_auth_conf.php` since
`b7b0031` (outside the #1 hunks); the language file is unchanged.

## Markers added (`LITE FEATURE: alt_auth #1 otherdb outbound user sync`)

| File:line | Block |
|---|---|
| `eplugins/alt_auth/alt_auth_conf.php:51` | save `auth_signup` |
| `eplugins/alt_auth/alt_auth_conf.php:81` | default `auth_signup` = 0 |
| `eplugins/alt_auth/alt_auth_conf.php:189` | Yes/No form row (the `$text` string is split before the row; HTML output unchanged) |
| `eplugins/alt_auth/e_event.php:26` | new file |
| `eplugins/alt_auth/e_event.php:67` | `auth_signup` read with default |
| `eplugins/alt_auth/e_event.php:125` | `quoteIdentifier()` validation, fail closed |
| `eplugins/alt_auth/languages/English/admin_alt_auth.php:105` | `LAN_ALT_81` |
| `eplugins/alt_auth/languages/English/admin_alt_auth.php:121` | extended `LAN_ALT_AUTH_HELP` |
| `eplugins/alt_auth/plugin.xml:15` | `auth_signup` main pref (XML comment) |

## DB / prefs / version (§4.5)

- No new DB tables or columns in Lite. `e_event.php` inserts rows into the **external** otherdb table only.
- New core pref `auth_signup` (default 0), declared in `plugin.xml` `<mainPrefs>`.
- `plugin.xml` version stays `0.4.1` (upstream). Existing installs get the pref and the `e_event` hook only after
  the plugin is upgraded / plugin directories are rescanned; until then the code reads the default 0.
- Called functions and classes exist in Lite: `login` event (`ehandlers/login.php:898`, data has `user_id`),
  `e107::user()`, `e107::getPref($name, $default)`, `UserHandler::HashPassword()`, `e107::getLog()->addEvent()`,
  `E_LOG_WARNING`, `LOG_TO_ADMIN`, `alt_auth_base::altAuthGetParams()`, `quoteIdentifier()`; the `e_event`
  addon contract (`<plugin>_event::config()` with `name` / `function`) matches `ehandlers/event_class.php:54-65`.

## Markers before / after (lines, `git grep -F`)

| Marker | php | js | css | xml |
|---|---|---|---|---|
| `LITE MODIFICATION` | 47 → 47 | 0 → 0 | 0 → 0 | 1 → 1 |
| `LITE FEATURE` | 3 → 11 | 0 → 0 | 0 → 0 | 0 → 1 |
| `LITE-SKIP` | 86 → 86 | 0 → 0 | 0 → 0 | 0 → 0 |

## Checks

- `php -l`: all 23 upstream PHP files and the 3 changed PHP files (incl. new `e_event.php`) – no syntax errors.
- `plugin.xml` parses (SimpleXML); `<mainPrefs>` lists 5 prefs including `auth_signup`.
- Language file returns an array containing `LAN_ALT_81`.
- `git diff --name-only main..add-alt-auth`: only files under `eplugins/alt_auth/`.
- `git status` clean on `add-alt-auth`; no `.rej` / `.orig`.
- `add-alt-auth` pushed to `origin` (`1fbf510d28`). Nothing merged, no PR, nothing pushed to `main`.
