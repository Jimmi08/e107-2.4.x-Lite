# Upstream PRs on Lite — report 2026-12-05-0815 (UTC): #7035 update, dashboard guard

Follows `audit/upstream-prs-report-2026-12-04-0904.md`. Registry: `audit/upstream-prs.md`.

## HEAD and PR heads
- Branch `upstream-prs-2026-12-04`. HEAD before the run: expected `0655cee…`, actual `0655cee69ca9b9d71e3093c5fe88717a4054c9d4` (2026-12-04T09:04:47+00:00) — match.
- Upstream `master`: `917397200095fd477a4f2a0f30f622e659645c3f` (unchanged).
- #7035 head: expected `ecf374c31ccfca3ed9bbdb85241acf148c69a693`, actual `ecf374c31ccfca3ed9bbdb85241acf148c69a693` — match. Old head on this branch: `db147e97ef7648686bf884697e5e5d5317a64208`.
- #7031 head: expected `9314a70304db2fe55696b6e9dc847ebec2b9cd82`, actual `9314a70304db2fe55696b6e9dc847ebec2b9cd82` — match; it is an ancestor of the #7035 head (still contained).
- Lite `main` untouched.

## #7035 delta (old head → new head), Lite commit `d3b3a5f409619f8fc2ea7d9fc7a248a9153b423e`
Diff `db147e97e..ecf374c31`, 4 files for Lite. Dropped: `e107_tests/tests/acceptance/AdminThemeSelectionCest.php`, `e107_tests/tests/unit/e_themeTest.php`. `e107_admin/boot.php` is not in the delta.

| File | Change | Markers |
|---|---|---|
| `class2.php:1093` | `e_theme::getAdminStyle()` renamed to `getAdminCss()` (variable `$adminCss`) | none added — block already under the #7035 marker at `class2.php:1086` |
| `eadmin/admin.php:59` | cascade/beginner block replaced by `$pref['adminstyle'] = themeHandler::getAdminStyle(varset($pref['adminstyle']));` | added `eadmin/admin.php:58` |
| `eadmin/admin.php:102` | late `if (!isset($pref['adminstyle'])) …` line removed | added `eadmin/admin.php:102` (at the place of the removed line) |
| `ehandlers/e107_class.php:3396` | rename to `getAdminCss()` | none added — block already under the marker at `e107_class.php:3391` |
| `ehandlers/theme_handler.php` (constructor, `getAdminCss()`, `initTheme`, `renderThemeConfig`-area) | rename `getAdminStyle()` → `getAdminCss()` in four places | none added — all four blocks already carry the marker |
| `ehandlers/theme_handler.php:1488` | new `themeHandler::getAdminStyle($style)` | added (above its docblock) |
| `ehandlers/theme_handler.php:2495` | Theme Manager style picker reads the effective style | added, 2 markers (the two changed lines) |

- Markers added: 5 (`eadmin/admin.php` 2, `ehandlers/theme_handler.php` 3). Markers removed: 0 — the new head returns no block to upstream `master` code.
- `#7035` markers per file now: `class2.php` 2, `eadmin/admin.php` 2, `eadmin/auth.php` 1, `eadmin/boot.php` 1, `eadmin/footer.php` 1, `eadmin/header.php` 1, `eadmin/theme.php` 3, `ecore/shortcodes/batch/admin_shortcodes.php` 1, `ehandlers/e107_class.php` 12, `ehandlers/e_render_class.php` 2, `ehandlers/js_manager.php` 1, `ehandlers/library_manager.php` 2, `ehandlers/sitelinks_class.php` 1, `ehandlers/theme_handler.php` 10, `elanguages/English/admin/lan_theme.php` 1, `ethemes/bootstrap3/admin_theme.php` 1.
- `eadmin/admin.php`: the Lite marker "'dashboard' added to the adminstyle whitelist" and the whitelist line `array('infopanel', 'flexpanel', 'dashboard')` are unchanged; the hunk did not touch the whitelist line. No STOP.
- `git apply --3way` reported conflicts in `ehandlers/theme_handler.php` at two places. Cause: the `PR #7035` marker lines added on 2026-12-04 sit directly above the renamed lines. No Lite-protected code was involved; resolved by keeping the marker and taking the new upstream lines.
- `php -l`: no syntax errors in the four files (PHP 8.3.6).

## §2.4 verification (by reading code)
- `themeHandler::getAdminStyle('dashboard')` → `'dashboard'`. Read the whole method: it returns `infopanel` only for `cascade` / `beginner` or when `e_ADMIN.'includes/'.$style.'.php'` is not readable. `eadmin/includes/dashboard.php` exists (next to `infopanel.php`, `flexpanel.php`). Not executed, only read; assumption: `e_ADMIN` points at `eadmin/` as everywhere else in Lite.
- `ethemes/backend/admin_theme.php` (Lite commit `5b49811`) is still correct: it loads `admin_style.css`, `ie_all.css`, the colorpicker CSS and inline CSS, not the admin skin. Core loads the skin in `class2.php` through `e_theme::getAdminCss()` (renamed only, same behaviour). Nothing in Lite still calls `e_theme::getAdminStyle()` as an instance method.

## Dashboard guard, Lite commit `92aa552dcdeac1e1108ebceb0a1b369d9f676dcd`
- **Cause:** the `dashboard` style reads its layout from `dashboard_template.php`, which only `ethemes/backend/templates/` ships. With another admin theme `e107::getTemplate(false, 'dashboard', 'positions')` returns `false`, `(array) false` became `[false]`, and `render()` ended in `ksort(): Argument #1 must be of type array, false given`. The upstream fallback in #7035 does not cover it, because `eadmin/includes/dashboard.php` exists.
- **Change** (`eadmin/includes/dashboard.php`, Lite-only, no marker):
  - line 50: new property `$fallback`;
  - constructor, lines 68–80: only array values of the `positions` template are kept; when none remain, `eadmin/includes/infopanel.php` is loaded, `adminstyle_infopanel` is created and the constructor returns;
  - `render()`, line 690: when the fallback exists, it renders and `render()` returns.
- **Deviation from the task text:** the infopanel object is created in the constructor, not in `render()`. Reason (read in `infopanel.php`): its constructor queues inline JS (update checks) and handles the "my e107" form post; `admin.php` creates the style object before the header, and calls `render()` at the end of the page. Created only in `render()`, the scripts would be queued after the header. The result is as asked: no positions → the page renders as infopanel.
- With the fallback active the constructor skips the drag-and-drop CSS/JS and the layout POST handling of the dashboard.
- No pref is changed or saved. `eadmin/admin.php` is not touched by this commit. No other file uses `adminstyle_dashboard`.
- `php -l`: no syntax errors.

## Markers

| Variant | php/js/css before → after | xml before → after |
|---|---|---|
| `LITE MODIFICATION` | 181 → 186 | 5 → 5 |
| `LITE FEATURE` | 3 → 3 | 0 → 0 |
| `LITE-SKIP` | 86 → 86 | 0 → 0 |

Added: 5 × `upstream PR #7035 (pending merge)`. Removed: none.

## Test list
1. Admin theme `backend` with adminstyle `dashboard`: the Lite dashboard loads, drag and drop works for the main admin.
2. Switch the admin theme to `bootstrap3` with adminstyle still `dashboard`: the admin home loads as infopanel, no fatal error, the stored adminstyle stays `dashboard`.
3. Theme Manager » Admin tab: the style picker shows a valid selection.
4. Switch back to `backend`: the Lite dashboard is back.
5. The admin skin loads exactly once (page source / Network tab).
6. In step 2 also check the browser console: the infopanel update-check scripts run without errors.

## Checks
- `git status` clean, no `.rej` / `.orig`. No amend, no force-push, no merge, no PR, nothing pushed to `main`.
- Commits of this run: `d3b3a5f40` (#7035 update), `92aa552dc` (dashboard guard), plus this registry/report commit.
