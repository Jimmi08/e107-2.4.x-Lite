# Upstream PRs on Lite — report 2026-12-04-0756 (UTC)

## Baseline

- Lite `main` HEAD: `aa16ea10f2492ef9e9ad23eb186e8bded32109bd` (2026-12-03T09:49:28+00:00), contains `sync-upstream-2026-12-03`.
- Upstream `master` at the time of the run: `917397200095fd477a4f2a0f30f622e659645c3f`.
- Branch: `upstream-prs-2026-12-04` (created from `main`).
- Registry: `audit/upstream-prs.md`.
- Result: 10 of 11 PRs applied (status `testing`), #7022 skipped. All expected head SHAs matched.

## #6895 — fix(plugin_class): pass plugin path to getPluginRecord() in install_plugin_xml()

- Head SHA: expected `b59be56ec4ce5a333e86bbdab96e4c3dbc561bf4`, actual `b59be56ec4ce5a333e86bbdab96e4c3dbc561bf4` — match.
- Lite commit: `48d6f33e6f31c63866985a23e411d0638c811832`
- Files changed / added: `ehandlers/plugin_class.php`
- Dropped paths: none
- Markers added (1): `ehandlers/plugin_class.php:3028`
- STOP: none.
- `php -l`: no syntax errors in all changed/added PHP files (PHP 8.3.6).

## #6985 — fix(news): remove the news category Manager field that nothing reads

- Head SHA: expected `a1edce4cc38d58b93a0c18e20623f6216bfd20a4`, actual `a1edce4cc38d58b93a0c18e20623f6216bfd20a4` — match.
- Lite commit: `6fe99718c099247d9bf67fae7498f0257393f6b6`
- Files changed / added: `eadmin/newspost.php`
- Dropped paths: `e107_tests/tests/unit/newspostCategoryManagerTest.php`
- Markers added (2): `eadmin/newspost.php:145`, `eadmin/newspost.php:152`
- STOP: none.
- `php -l`: no syntax errors in all changed/added PHP files (PHP 8.3.6).

## #7028 — feat(page): fall back to the Meta image for related pages with no menu image

- Head SHA: expected `04a54aa4bb378c156c1310f6f6856a9852cfbbed`, actual `04a54aa4bb378c156c1310f6f6856a9852cfbbed` — match.
- Lite commit: `6bbfc076641907abb0e297b62a4980e2a64faea0`
- Files changed / added: `eplugins/page/e_related.php`, `eplugins/page/plugin.xml`
- Dropped paths: `e107_tests/tests/_support/Test/CoreColumns.php`, `e107_tests/tests/_support/Test/CoreTable.php`, `e107_tests/tests/_support/Test/PageRows.php`, `e107_tests/tests/unit/cpageFailedSaveTest.php`, `e107_tests/tests/unit/cpageOverviewDeleteTest.php`, `e107_tests/tests/unit/cpageScriptAddressTest.php`, `e107_tests/tests/unit/linksAdminScriptAddressTest.php`, `e107_tests/tests/unit/pageVisibilityTest.php`, `e107_tests/tests/unit/plugins/page/page_e_relatedTest.php`
- Markers added (4): `eplugins/page/e_related.php:46`, `eplugins/page/e_related.php:50`, `eplugins/page/e_related.php:54`, `eplugins/page/plugin.xml:2`
- `eplugins/page/plugin.xml`: version 1.0.1 → 1.0.3 (as in the PR).
- STOP: none.
- `php -l`: no syntax errors in all changed/added PHP files (PHP 8.3.6). XML parses.

## #7007 — fix(perms): pass an empty code for any admin and save one perm format

- Head SHA: expected `405c35072b3d913dcfe168dd67e9982d9038a60b`, actual `405c35072b3d913dcfe168dd67e9982d9038a60b` — match.
- Lite commit: `c77e98d663d0b15a8ab46260aa443c0deba4247f`
- Files changed / added: `eadmin/users.php`, `ehandlers/user_handler.php`
- Dropped paths: `e107_tests/tests/_support/Test/Unit.php`, `e107_tests/tests/acceptance/AdminRoutePermsCest.php`, `e107_tests/tests/unit/e_userpermsTest.php`, `e107_tests/tests/unit/usersAdminEditFieldsTest.php`
- Markers added (6): `eadmin/users.php:848`, `eadmin/users.php:2465`, `ehandlers/user_handler.php:2841`, `ehandlers/user_handler.php:2858`, `ehandlers/user_handler.php:2889`, `ehandlers/user_handler.php:2945`
- STOP: none.
- `php -l`: no syntax errors in all changed/added PHP files (PHP 8.3.6).

## #7009 — fix(lancheck): report a language file PHP cannot parse

- Head SHA: expected `a51156732466c1ae8a0eb44dfacbd63375274735`, actual `a51156732466c1ae8a0eb44dfacbd63375274735` — match.
- Lite commit: `7e00df1c424a2431b87cc51af97fe3476b61bbad`
- Files changed / added: `eadmin/lancheck.php`, `ehandlers/Shims/Internal/ParseErrorTrait.php` (new), `ehandlers/Shims/InternalShimsTrait.php`, `elanguages/English/admin/lan_lancheck.php`
- Dropped paths: `e107_tests/tests/unit/e107/Shims/ParseErrorTest.php`, `e107_tests/tests/unit/lancheckTest.php`
- Markers added (21): `eadmin/lancheck.php:351`, `eadmin/lancheck.php:768`, `eadmin/lancheck.php:856`, `eadmin/lancheck.php:1160`, `eadmin/lancheck.php:1185`, `eadmin/lancheck.php:1200`, `eadmin/lancheck.php:1205`, `eadmin/lancheck.php:1213`, `eadmin/lancheck.php:1222`, `eadmin/lancheck.php:1343`, `eadmin/lancheck.php:1515`, `eadmin/lancheck.php:1571`, `eadmin/lancheck.php:1589`, `eadmin/lancheck.php:1604`, `eadmin/lancheck.php:1609`, `eadmin/lancheck.php:1620`, `eadmin/lancheck.php:1632`, `ehandlers/Shims/Internal/ParseErrorTrait.php:12`, `ehandlers/Shims/InternalShimsTrait.php:20`, `elanguages/English/admin/lan_lancheck.php:20`, `elanguages/English/admin/lan_lancheck.php:50`
- STOP: none.
- `php -l`: no syntax errors in all changed/added PHP files (PHP 8.3.6).

## #6983 — feat(featurebox): custom fields per item, defined on the category

- Head SHA: expected `917a92cf92c27e9b394c57ad127ee4e8e6ee5074`, actual `917a92cf92c27e9b394c57ad127ee4e8e6ee5074` — match.
- Lite commit: `b6405af6c0b5470182a933897f8bcc2814792add`
- Files changed / added: `eplugins/featurebox/admin_config.php`, `eplugins/featurebox/featurebox_setup.php`, `eplugins/featurebox/featurebox_sql.php`, `eplugins/featurebox/includes/item.php`, `eplugins/featurebox/languages/English_admin_featurebox.php`, `eplugins/featurebox/plugin.xml`
- Dropped paths: `e107_tests/tests/_support/Test/FeatureboxColumns.php`, `e107_tests/tests/_support/Test/FeatureboxItems.php`, `e107_tests/tests/unit/plugins/featurebox/featureboxCategoryUpgradeTest.php`, `e107_tests/tests/unit/plugins/featurebox/featureboxItemFieldTest.php`, `e107_tests/tests/unit/plugins/featurebox/featurebox_adminFieldsTest.php`, `e107_tests/tests/unit/plugins/featurebox/featurebox_adminScriptAddressTest.php`
- Markers added (13): `eplugins/featurebox/admin_config.php:65`, `eplugins/featurebox/admin_config.php:80`, `eplugins/featurebox/admin_config.php:169`, `eplugins/featurebox/admin_config.php:182`, `eplugins/featurebox/admin_config.php:260`, `eplugins/featurebox/admin_config.php:295`, `eplugins/featurebox/admin_config.php:324`, `eplugins/featurebox/admin_config.php:351`, `eplugins/featurebox/admin_config.php:367`, `eplugins/featurebox/featurebox_setup.php:105`, `eplugins/featurebox/includes/item.php:121`, `eplugins/featurebox/languages/English_admin_featurebox.php:49`, `eplugins/featurebox/plugin.xml:3`
- Accepted deviations: `featurebox_sql.php` has no marker (SQL after `<?php exit; ?>`); in `featurebox_setup.php` the marker is above the `createTableRaw()` statement (the changed line is inside an SQL string).
- STOP: none.
- `php -l`: no syntax errors in all changed/added PHP files (PHP 8.3.6). XML parses.

## #7016 — feat(ssl): list stored http:// leftovers and ask browsers to upgrade them under Use SSL only

- Head SHA: expected `a23d58b1f9d6a4178ffd5ae9950d67d134bd1eef`, actual `a23d58b1f9d6a4178ffd5ae9950d67d134bd1eef` — match.
- Lite commit: `2c9fa46731d31a222b302bacfad313a04f335101`
- Files changed / added: `class2.php`, `eadmin/db.php`, `elanguages/English/admin/lan_db.php`
- Dropped paths: `e107_tests/tests/_support/Helper/ForumFixture.php`, `e107_tests/tests/acceptance/UseSslOnlyHeaderCest.php`, `e107_tests/tests/unit/dbHttpContentTest.php`
- Markers added (10): `class2.php:451`, `eadmin/db.php:185`, `eadmin/db.php:214`, `eadmin/db.php:383`, `eadmin/db.php:856`, `eadmin/db.php:892`, `eadmin/db.php:933`, `eadmin/db.php:964`, `eadmin/db.php:972`, `elanguages/English/admin/lan_db.php:147`
- STOP: none.
- `php -l`: no syntax errors in all changed/added PHP files (PHP 8.3.6).

## #7022 — fix(online): leave the SEF feed out of flood counting, and answer 429 and 403

- Head SHA: expected `52b582e1ff5e3788c4174188e8104f6ed88a0512`, actual `52b582e1ff5e3788c4174188e8104f6ed88a0512` — match.
- Lite commit: none (skipped).
- Dropped paths: `e107_plugins/_blank/e_url.php`, `e107_plugins/_blank/plugin.xml`, `e107_tests/tests/acceptance/FloodBanCest.php`, `e107_tests/tests/unit/e_urlTest.php`
- **STOP 1:** `ehandlers/application.php` did not apply cleanly (conflict in `e_url::run()`).
  - Cause: the PR is based on `784303bd` and does not know `e_url::routeRequest()` and the path-only retry from `c5c5667e4` (upstream #7026), which Lite already has. Lite's file equals upstream `master`; the PR conflicts with upstream `master` itself.
  - Conflicting hunk in short: Lite/`master` has `run()` → `list($path, $query) = …` → `routeRequest($request, $asked)` → retry with the path alone, returning `$matched ? null : false`. The PR replaces `run()` with `matchRoute()` + private `matches()` (collects matches into `$this->_matches`) + a new `run()` that iterates them; it has no `routeRequest()`, so the retry would be lost.
  - Instruction received: skip the PR, do not resolve by hand, leave no partial changes. Resolution: `git reset --hard`, nothing from #7022 is in the tree; registry status `skipped — conflicts with upstream master`.
  - The other files applied cleanly in the dry run (`class2.php`, `ehandlers/iphandler_class.php`, `ehandlers/online_class.php`, `eplugins/rss_menu/e_url.php`); `eplugins/rss_menu/plugin.xml` is already 1.4.2 in Lite (no-op).

## #6976 — fix(front): real 404 and 500 statuses for a failed dispatch, with the error pages on the route table

- Head SHA: expected `af85f2c451eea1f04143127b7ae8578ffa2c11a5`, actual `af85f2c451eea1f04143127b7ae8578ffa2c11a5` — match.
- Lite commit: `817683990a7f7e48aa24287df4e154b573e94770`
- Files changed / added: `ecore/controllers/system/error.php`, `ecore/dispatch.php`, `ecore/route_table.php` (new), `ecore/routes.php`, `ehandlers/Routing/Route.php`, `ehandlers/Routing/RouteMatch.php`, `ehandlers/Routing/RouteTable.php`, `ehandlers/System/ErrorPage.php` (new), `ehandlers/application.php`
- Dropped paths: `e107_tests/tests/acceptance/FrontControllerStatusCest.php`, `e107_tests/tests/unit/e107/Routing/RouteTableTest.php`, `e107_tests/tests/unit/e107/System/ErrorPageTest.php`, `e107_tests/tests/unit/eFrontTest.php`, `e107_tests/tests/unit/fixtures/FrontControllerFixture.php`, `e107_tests/tests/unit/routesTest.php`
- Markers added (23): `ecore/controllers/system/error.php:51`, `ecore/controllers/system/error.php:60`, `ecore/dispatch.php:16`, `ecore/route_table.php:12`, `ecore/routes.php:17`, `ecore/routes.php:40`, `ehandlers/Routing/Route.php:29`, `ehandlers/Routing/Route.php:41`, `ehandlers/Routing/Route.php:58`, `ehandlers/Routing/Route.php:95`, `ehandlers/Routing/RouteMatch.php:15`, `ehandlers/Routing/RouteTable.php:62`, `ehandlers/System/ErrorPage.php:10`, `ehandlers/application.php:350`, `ehandlers/application.php:465`, `ehandlers/application.php:472`, `ehandlers/application.php:539`, `ehandlers/application.php:544`, `ehandlers/application.php:700`, `ehandlers/application.php:707`, `ehandlers/application.php:713`, `ehandlers/application.php:717`, `ehandlers/application.php:3317`
- One `e107_core/route_table.php` path appears in a docblock comment; kept in upstream form as instructed.
- STOP: none.
- `php -l`: no syntax errors in all changed/added PHP files (PHP 8.3.6).

## #6973 — feat(tinymce4): serve the editor engine from the site

- Head SHA: expected `8020e0616718e7bd75c1b0af189d1773d39751de`, actual `8020e0616718e7bd75c1b0af189d1773d39751de` — match.
- Lite commit: `7a9b28c2f94ba6701b3b75a01c41a8a5f903b9c4`
- Files changed / added: `ehandlers/js_manager.php`, `eplugins/tinymce4/e_footer.php`, `eplugins/tinymce4/engines/.gitattributes` (new), `eplugins/tinymce4/plugin.xml`, plus 85 vendored files under `eplugins/tinymce4/engines/tinymce4/`
- Dropped paths: `e107_tests/docker/entrypoint.sh`, `e107_tests/tests/_data/editor/engine-tinymce4.sha256`, `e107_tests/tests/_data/outbound-endpoints.yml`, `e107_tests/tests/_support/Helper/Editor.php`, `e107_tests/tests/acceptance/EditorEngineScriptCest.php`, `e107_tests/tests/unit/e_jsmanagerTest.php`, `e107_tests/tests/unit/e_navigationTest.php`, `e107_tests/tests/unit/plugins/tinymce4/engineManifestTest.php`, `e107_tests/tests/webdriver.suite.yml`, `e107_tests/tests/webdriver/EditorEngineFromTheSiteCest.php`
- Markers added (4): `ehandlers/js_manager.php:1730`, `eplugins/tinymce4/e_footer.php:34`, `eplugins/tinymce4/plugin.xml:2`, `eplugins/tinymce4/plugin.xml:5`
- 86 vendored engine files under `eplugins/tinymce4/engines/tinymce4/` (the task text said 85), no marker, blob-identical to the PR (checked for all 86).
- Mapping note: the literal `tinymce4/engines/` in `ehandlers/js_manager.php` is plugin-relative, no mapping needed.
- STOP: none.
- `php -l`: no syntax errors in all changed/added PHP files (PHP 8.3.6). XML parses.

## #7035 — feat(admin): let the admin theme override the admin templates from its templates/ folder

- Head SHA: expected `db147e97ef7648686bf884697e5e5d5317a64208`, actual `db147e97ef7648686bf884697e5e5d5317a64208` — match.
- Lite commit: `ed835064dea3d88f11d79eda1d455db6c18815e1`
- Files changed / added: `class2.php`, `eadmin/auth.php`, `eadmin/boot.php`, `eadmin/footer.php`, `eadmin/header.php`, `eadmin/theme.php`, `ecore/shortcodes/batch/admin_shortcodes.php`, `ehandlers/e107_class.php`, `ehandlers/e_render_class.php`, `ehandlers/js_manager.php`, `ehandlers/library_manager.php`, `ehandlers/sitelinks_class.php`, `ehandlers/theme_handler.php`, `elanguages/English/admin/lan_theme.php`, `ethemes/bootstrap3/admin_theme.php`
- Dropped paths: `e107_tests/tests/_data/adminside_class/theme.php`, `e107_tests/tests/_data/adminside_class/theme.xml`, `e107_tests/tests/_data/adminside_legacy/theme.php`, `e107_tests/tests/_data/adminside_legacy/theme.xml`, `e107_tests/tests/_data/admintemplates_define/templates/admin_icons_template.php`, `e107_tests/tests/_data/admintemplates_folder/templates/admin_icons_template.php`, `e107_tests/tests/_data/admintemplates_folder/templates/admin_template.php`, `e107_tests/tests/_data/admintemplates_root/admin_icons_template.php`, `e107_tests/tests/_data/admintemplates_root/admin_template.php`, `e107_tests/tests/_support/Helper/ThemeFixture.php`, `e107_tests/tests/acceptance/AdminThemeSelectionCest.php`, `e107_tests/tests/unit/e107TemplateSourceTest.php`, `e107_tests/tests/unit/e_themeTest.php`
- Markers added (37): `class2.php:1039`, `class2.php:1086`, `eadmin/auth.php:27`, `eadmin/boot.php:285`, `eadmin/footer.php:116`, `eadmin/header.php:565`, `eadmin/theme.php:409`, `eadmin/theme.php:893`, `eadmin/theme.php:954`, `ecore/shortcodes/batch/admin_shortcodes.php:1991`, `ehandlers/e107_class.php:1898`, `ehandlers/e107_class.php:1904`, `ehandlers/e107_class.php:1916`, `ehandlers/e107_class.php:3313`, `ehandlers/e107_class.php:3323`, `ehandlers/e107_class.php:3333`, `ehandlers/e107_class.php:3391`, `ehandlers/e107_class.php:3413`, `ehandlers/e107_class.php:3425`, `ehandlers/e107_class.php:3441`, `ehandlers/e107_class.php:3727`, `ehandlers/e107_class.php:3755`, `ehandlers/e_render_class.php:37`, `ehandlers/e_render_class.php:90`, `ehandlers/js_manager.php:2103`, `ehandlers/library_manager.php:1735`, `ehandlers/library_manager.php:2062`, `ehandlers/sitelinks_class.php:1406`, `ehandlers/theme_handler.php:81`, `ehandlers/theme_handler.php:208`, `ehandlers/theme_handler.php:255`, `ehandlers/theme_handler.php:1330`, `ehandlers/theme_handler.php:2188`, `ehandlers/theme_handler.php:3134`, `ehandlers/theme_handler.php:3139`, `elanguages/English/admin/lan_theme.php:123`, `ethemes/bootstrap3/admin_theme.php:23`
- **§4 decisions applied (no stop):** `eadmin/auth.php` (Lite force-theme block removed as in the PR), `eadmin/header.php` (`'admin'` value taken). Both reported by `git apply --3way` as conflicts, resolved as decided.
- **STOP 2:** `ecore/shortcodes/batch/admin_shortcodes.php` ~line 1991 — PR hunk `getCoreTemplate('admin', 'nav', false)` → `'admin'` hit the Lite marker `// LITE MODIFICATION: admin template override allowed.` (`'nav', true`).
  - Instruction received: resolve as `eadmin/header.php` — take `'admin'`, remove the old marker with its whole comment block, add the PR #7035 marker, count as the third "removed by instruction". Done.
- Other Lite markers in files of this PR are untouched: `eadmin/theme.php:122`, `ehandlers/e107_class.php` ("no phone-home"), `admin_shortcodes.php` (whole-method marker ~692, external links ~2295).
- `php -l`: no syntax errors in all changed/added PHP files (PHP 8.3.6).

## #7035 — §4 verification (by reading code)

- `e_theme::hasAdminSide('backend')` → **true**. Read: `hasAdminSide()` and `inScope()` in `ehandlers/theme_handler.php`, `e_theme::load()`, the `stylesheets` parsing of `theme.xml` (`theme_handler.php` ~line 1153, scope attribute), and `ethemes/backend/theme.xml`. The folder name matches `[A-Za-z0-9_-]+`, `ethemes/backend/theme.php` exists (so `load()` puts it into `_data`), `theme.xml` declares `css/admin-exas-core.css` with `scope='admin'`, and `admin_theme.php` exists. Not executed, only read. Note: `load()` reads the theme list from cache (`Meta_theme`, 2 h) — clear the cache if the check misbehaves in a test.
- `ecore/xml/default_install.xml` still sets `admintheme` to `backend`; its XML marker (line 16) is unchanged; the file is not in the diff.
- `eadmin/admin.php` dashboard whitelist marker (line 63) is not touched; the file is not in the diff.
- `ethemes/backend/templates/` holds `admin_template.php`, `admin_icons_template.php`, `dashboard_template.php` — the `'admin'` override reads `templates/` only (never the theme root), which fits Lite.

## Dependent Lite commit

- `5b49811796b7c133fa334acc94145d2695a6a98d` "backend: core loads the admin skin (needs upstream PR #7035)": removed two lines from `ethemes/backend/admin_theme.php` (`$adminStyle = e107::pref('core', 'admincss', …); e107::css('theme', $adminStyle);`). `$adminStyle` was used nowhere else in the file. No marker (Lite-only theme). Reverted together with #7035.

## Test notes

- After #7035 the admin skin (`css/admin-exas-core.css`) must load **exactly once** — check the page source / Network tab on any admin page.
- Load order changed: core now loads the skin before `admin_theme.php` runs, so the skin comes before the theme's inline CSS (`:root {…}`, `custom_css`). Check that custom CSS still wins.
- The forced `admintheme = backend` in `eadmin/auth.php` is gone. A site whose stored `admintheme` is not `backend` no longer switches by itself; a stored theme without an admin side falls back to `bootstrap3` (`e107::getThemeInfo('admin')`).
- Theme Manager: `backend` should now be selectable as admin theme (the hard-coded `approvedAdminThemes` list is gone).
- #6976: a bad route should answer with a themed 404 / 500 and the real status code.
- #6973: the editor must load from `eplugins/tinymce4/engines/tinymce4/tinymce.min.js`, no request to cdnjs.

## Database changes / plugin upgrades

| PR | Plugin | Version | What the upgrade does |
|---|---|---|---|
| #6983 | featurebox | 1.2 → 1.3 (`installRequired="true"`) | New columns `featurebox.fb_fields` (mediumtext) and `featurebox_category.fb_category_fields` (mediumtext) in `featurebox_sql.php`. `featurebox_setup::upgrade_required()` only checks that the category table exists; the update notice comes from the version compare in `ehandlers/plugin_class.php` (~line 1675, read). Assumption, not read to the end: the plugin upgrade syncs the tables from `featurebox_sql.php` and adds both columns. **Run the plugin upgrade and check both columns.** |
| #6973 | tinymce4 | 1.0.1 → 1.1.0 (`installRequired="true"`) | No SQL file changes; `upgrade_pre()`/`upgrade_post()` in `tinymce4_setup.php` are empty. The upgrade only stores the new version. |
| #7028 | page | 1.0.1 → 1.0.3 (`installRequired="false"`) | No setup file, no SQL file. Nothing to upgrade. |
| #7022 | rss_menu | — | Skipped. Lite already has 1.4.2 from upstream `master`. |

No other PR changes a schema or a plugin version.

## Markers

| Variant | Before (php/js/css) | After (php/js/css) | Before (xml) | After (xml) |
|---|---|---|---|---|
| `LITE MODIFICATION` | 49 | 163 | 1 | 5 |
| `LITE FEATURE` | 3 | 3 | 0 | 0 |
| `LITE-SKIP` | 86 | 86 | 0 | 0 |

php/js/css: 49 + 117 added − 3 removed = 163. xml: 1 + 4 added = 5.

**Added (`upstream PR #N (pending merge)`):**

| PR | php/js/css | xml |
|---|---|---|
| #6895 | 1 | 0 |
| #6985 | 2 | 0 |
| #7028 | 3 | 1 |
| #7007 | 6 | 0 |
| #7009 | 21 | 0 |
| #6983 | 12 | 1 |
| #7016 | 10 | 0 |
| #7022 | 0 (skipped) | 0 |
| #6976 | 23 | 0 |
| #6973 | 2 | 2 |
| #7035 | 37 | 0 |
| **Total** | **117** | **4** |

**Removed by instruction (3, all in #7035):**
- `eadmin/auth.php` — `// LITE MODIFICATION: force Lite admin theme (backend/dashboard/admin-exas-core.css)`
- `eadmin/header.php` — `// LITE MODIFICATION: admin template override allowed.`
- `ecore/shortcodes/batch/admin_shortcodes.php` — `// LITE MODIFICATION: admin template override allowed.` (with its comment block)

No `//LITE-SKIP` line was uncommented. No other existing marker was changed.

## Deviations from the task text (accepted)

- `eplugins/featurebox/featurebox_sql.php`: no marker; listed under files without marker.
- `eplugins/featurebox/featurebox_setup.php`: marker above the statement, not above the changed line.
- Intermediate pushes after each PR instead of one push at the end.
- Hunks separated only by blank lines or braces share one marker.
- A marker for a change inside a docblock stands above the docblock.
- The run was interrupted twice by a STOP; the unfinished #7035 work was discarded once and re-applied from the same PR head.

## Checks

- `git diff --name-only main..HEAD`: 133 files with this report = 45 PR files outside the engine + 86 vendored engine files + 1 dependent Lite file (`ethemes/backend/admin_theme.php`) + 2 files in `audit/`. Nothing else.
- Files outside the engine folder:
  - `audit/upstream-prs.md`
  - `class2.php`
  - `eadmin/auth.php`
  - `eadmin/boot.php`
  - `eadmin/db.php`
  - `eadmin/footer.php`
  - `eadmin/header.php`
  - `eadmin/lancheck.php`
  - `eadmin/newspost.php`
  - `eadmin/theme.php`
  - `eadmin/users.php`
  - `ecore/controllers/system/error.php`
  - `ecore/dispatch.php`
  - `ecore/route_table.php`
  - `ecore/routes.php`
  - `ecore/shortcodes/batch/admin_shortcodes.php`
  - `ehandlers/Routing/Route.php`
  - `ehandlers/Routing/RouteMatch.php`
  - `ehandlers/Routing/RouteTable.php`
  - `ehandlers/Shims/Internal/ParseErrorTrait.php`
  - `ehandlers/Shims/InternalShimsTrait.php`
  - `ehandlers/System/ErrorPage.php`
  - `ehandlers/application.php`
  - `ehandlers/e107_class.php`
  - `ehandlers/e_render_class.php`
  - `ehandlers/js_manager.php`
  - `ehandlers/library_manager.php`
  - `ehandlers/plugin_class.php`
  - `ehandlers/sitelinks_class.php`
  - `ehandlers/theme_handler.php`
  - `ehandlers/user_handler.php`
  - `elanguages/English/admin/lan_db.php`
  - `elanguages/English/admin/lan_lancheck.php`
  - `elanguages/English/admin/lan_theme.php`
  - `eplugins/featurebox/admin_config.php`
  - `eplugins/featurebox/featurebox_setup.php`
  - `eplugins/featurebox/featurebox_sql.php`
  - `eplugins/featurebox/includes/item.php`
  - `eplugins/featurebox/languages/English_admin_featurebox.php`
  - `eplugins/featurebox/plugin.xml`
  - `eplugins/page/e_related.php`
  - `eplugins/page/plugin.xml`
  - `eplugins/tinymce4/e_footer.php`
  - `eplugins/tinymce4/plugin.xml`
  - `ethemes/backend/admin_theme.php`
  - `ethemes/bootstrap3/admin_theme.php`
  - `audit/upstream-prs-report-2026-12-04-0756.md`
- `git status`: clean; no `.rej` / `.orig` files; no conflict markers in changed files.
- No amend, no force-push. Nothing merged, no PR opened, nothing pushed to `main`.
- Push: branch `upstream-prs-2026-12-04` pushed to `origin` after each PR; final push after `git pull --rebase` follows this commit.
- Upstream tags fetched locally with `git fetch upstream` were not pushed.
