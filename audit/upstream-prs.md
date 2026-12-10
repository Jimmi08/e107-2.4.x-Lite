# Upstream PRs applied to Lite before upstream merge

Living file. Updated by every upstream sync. Branch: `upstream-prs-2026-12-04`. Upstream: `e107inc/e107`.

## Rules

- A PR merged into upstream `master` unchanged → at the next sync remove its `upstream PR #N` markers and take the files from upstream; status `merged upstream`.
- A PR merged with changes → STOP at its markers during the sync; decide.
- A PR still open → keep its markers. If its head SHA changed upstream, report it.
- A PR that fails testing → `git revert` its commit; status `rejected`. Dependent Lite commits listed under the PR are reverted together with it.
- Files of a PR inside directories that the sync takes fully from upstream (e.g. `ethemes/bootstrap3/`) must be re-checked against this registry before that directory is replaced.
- A skipped PR has no commit and no markers. Re-check it when its head SHA changes upstream.
- A PR applied later than its planned position keeps its own commit; note the order in "Notes per PR".

Marker text: `LITE MODIFICATION: upstream PR #N (pending merge)` (`//` in PHP/JS, `/* */` in CSS, `<!-- -->` in XML).

## Registry

| PR | Title | Upstream URL | Head SHA applied | Lite commit | Status | Files (Lite paths) | Files without marker |
|---|---|---|---|---|---|---|---|
| #6895 | fix(plugin_class): pass plugin path to getPluginRecord() in install_plugin_xml() | https://github.com/e107inc/e107/pull/6895 | `b59be56ec4ce5a333e86bbdab96e4c3dbc561bf4` | `48d6f33e6` | testing | `ehandlers/plugin_class.php` | — |
| #6985 | fix(news): remove the news category Manager field that nothing reads | https://github.com/e107inc/e107/pull/6985 | `a1edce4cc38d58b93a0c18e20623f6216bfd20a4` | `6fe99718c` | merged upstream (`9d0a6426a`, 2026-12-08) | `eadmin/newspost.php` | — |
| #7028 | feat(page): fall back to the Meta image for related pages with no menu image | https://github.com/e107inc/e107/pull/7028 | `04a54aa4bb378c156c1310f6f6856a9852cfbbed` | `6bbfc0766` | merged upstream (`061723ce3`, 2026-12-07) | `eplugins/page/e_related.php`, `eplugins/page/plugin.xml` | — |
| #7007 | fix(perms): pass an empty code for any admin and save one perm format | https://github.com/e107inc/e107/pull/7007 | `405c35072b3d913dcfe168dd67e9982d9038a60b` | `c77e98d66` | merged upstream (`86f712fda`, 2026-12-07) | `eadmin/users.php`, `ehandlers/user_handler.php` | — |
| #7009 | fix(lancheck): report a language file PHP cannot parse | https://github.com/e107inc/e107/pull/7009 | `a51156732466c1ae8a0eb44dfacbd63375274735` | `7e00df1c4` | merged upstream (`06b7ea342`, 2026-12-07) | `eadmin/lancheck.php`, `ehandlers/Shims/Internal/ParseErrorTrait.php` (new), `ehandlers/Shims/InternalShimsTrait.php`, `elanguages/English/admin/lan_lancheck.php` | — |
| #6983 | feat(featurebox): custom fields per item, defined on the category | https://github.com/e107inc/e107/pull/6983 | `917a92cf92c27e9b394c57ad127ee4e8e6ee5074` | `b6405af6c` | merged upstream (`14e84d893`, 2026-12-08) | `eplugins/featurebox/admin_config.php`, `eplugins/featurebox/featurebox_setup.php`, `eplugins/featurebox/featurebox_sql.php`, `eplugins/featurebox/includes/item.php`, `eplugins/featurebox/languages/English_admin_featurebox.php`, `eplugins/featurebox/plugin.xml` | `eplugins/featurebox/featurebox_sql.php` — SQL after `<?php exit; ?>`, a comment would land inside `CREATE TABLE` |
| #7016 | feat(ssl): list stored http:// leftovers and ask browsers to upgrade them under Use SSL only | https://github.com/e107inc/e107/pull/7016 | `a23d58b1f9d6a4178ffd5ae9950d67d134bd1eef` | `2c9fa4673` | merged upstream (`99430be2f`, 2026-12-07) | `class2.php`, `eadmin/db.php`, `elanguages/English/admin/lan_db.php` | — |
| #7022 | fix(online): leave the SEF feed out of flood counting, and answer 429 and 403 | https://github.com/e107inc/e107/pull/7022 | `75bbd2708a1b0119d2873fadacef84146af8d31c` | `c8560f3b9` | merged upstream (`2b3aaed41`, 2026-12-07) | `class2.php`, `ehandlers/application.php`, `ehandlers/iphandler_class.php`, `ehandlers/online_class.php`, `eplugins/rss_menu/e_url.php` | — |
| #6976 | fix(front): real 404 and 500 statuses for a failed dispatch, with the error pages on the route table | https://github.com/e107inc/e107/pull/6976 | `af85f2c451eea1f04143127b7ae8578ffa2c11a5` | `817683990` | merged upstream (`6494151de`, 2026-12-07) | `ecore/controllers/system/error.php`, `ecore/dispatch.php`, `ecore/route_table.php` (new), `ecore/routes.php`, `ehandlers/Routing/Route.php`, `ehandlers/Routing/RouteMatch.php`, `ehandlers/Routing/RouteTable.php`, `ehandlers/System/ErrorPage.php` (new), `ehandlers/application.php` | — |
| #6973 | feat(tinymce4): serve the editor engine from the site | https://github.com/e107inc/e107/pull/6973 | `8020e0616718e7bd75c1b0af189d1773d39751de` | `7a9b28c2f` | merged upstream (`f304ca81a`, 2026-12-07) | `ehandlers/js_manager.php`, `eplugins/tinymce4/e_footer.php`, `eplugins/tinymce4/engines/.gitattributes` (new), `eplugins/tinymce4/plugin.xml` | `eplugins/tinymce4/engines/tinymce4/` — 86 vendored files (TinyMCE 4 engine: min.js, css, fonts, images), byte-identical to the PR |
| #7035 | feat(admin): let the admin theme override the admin templates from its templates/ folder | https://github.com/e107inc/e107/pull/7035 | `ecf374c31ccfca3ed9bbdb85241acf148c69a693` | `ed835064d` + `d3b3a5f40` (update to the new head) | merged upstream (`19a1939f9`, 2026-12-07) | `class2.php`, `eadmin/admin.php`, `eadmin/auth.php`, `eadmin/boot.php`, `eadmin/footer.php`, `eadmin/header.php`, `eadmin/theme.php`, `ecore/shortcodes/batch/admin_shortcodes.php`, `ehandlers/e107_class.php`, `ehandlers/e_render_class.php`, `ehandlers/js_manager.php`, `ehandlers/library_manager.php`, `ehandlers/sitelinks_class.php`, `ehandlers/theme_handler.php`, `elanguages/English/admin/lan_theme.php`, `ethemes/bootstrap3/admin_theme.php` | — |

## Notes per PR

### #7022 — applied after an upstream update
- First head `52b582e1ff5e3788c4174188e8104f6ed88a0512` was skipped on 2026-12-04: it was based on `784303bd` and conflicted with upstream `master` in `e_url::run()` (it did not know `e_url::routeRequest()` and the path-only retry from `c5c5667e4`, upstream #7026).
- Upstream rebased the PR onto `master` `917397200`. New head `75bbd2708a1b0119d2873fadacef84146af8d31c` applied cleanly as Lite commit `c8560f3b9`.
- Commit order differs from the planned order: #7022 is the last PR commit on the branch, after #6976, #6973 and #7035 (no history rewrite). It applied cleanly on top of them.
- The new head no longer changes `rss_menu/plugin.xml` (Lite already has 1.4.2). No plugin version bump, no DB change.
- Dropped by rule (not in Lite): `e107_plugins/_blank/e_url.php`, `e107_plugins/_blank/plugin.xml`, `e107_tests/*`.

### #6983 — accepted marker deviations
- `eplugins/featurebox/featurebox_sql.php`: no marker (SQL after `<?php exit; ?>`).
- `eplugins/featurebox/featurebox_setup.php`: marker above the `createTableRaw()` statement, because the changed line is inside an SQL string.

### #7035 — dependent Lite commit and removed Lite markers
- Dependent Lite commit `5b4981179` "backend: core loads the admin skin (needs upstream PR #7035)" — `ethemes/backend/admin_theme.php` (Lite-only theme, no marker). If #7035 is rejected, revert both commits together (`5b4981179` first, then `ed835064d`).
- #7035 contains upstream #7031 (its base branch is `e107help/5722`). Do not apply #7031 separately. #7031 head: `9314a70304db2fe55696b6e9dc847ebec2b9cd82` (an ancestor of the #7035 head).
- Head history of #7035 on this branch: `db147e97ef7648686bf884697e5e5d5317a64208` (Lite commit `ed835064d`, 2026-12-04) → `ecf374c31ccfca3ed9bbdb85241acf148c69a693` (Lite commit `d3b3a5f40`, applied as the diff between the two heads; both sit on upstream `917397200`). If #7035 is rejected, revert `5b4981179`, `d3b3a5f40` and `ed835064d` together (newest first).
- Related Lite commit `92aa552dc` "dashboard: fall back to infopanel when the admin theme has no dashboard template" — `eadmin/includes/dashboard.php` (Lite-only file, no marker). It is **not** reverted together with #7035: it protects Lite on its own.
- Three older Lite markers were removed by instruction, because #7035 does the same thing properly:
  - `eadmin/auth.php` — `// LITE MODIFICATION: force Lite admin theme (backend/dashboard/admin-exas-core.css)` (whole block removed, as in the PR);
  - `eadmin/header.php` — `// LITE MODIFICATION: admin template override allowed.` (`header`, `modal`);
  - `ecore/shortcodes/batch/admin_shortcodes.php` — `// LITE MODIFICATION: admin template override allowed.` with its comment block (`nav`).
- If #7035 is rejected, `git revert` restores these three Lite blocks.
- `ethemes/bootstrap3/admin_theme.php` is changed by this PR and lies in a directory the sync takes fully from upstream.

### Sync 2026-12-08 (upstream `cc2d22cd3`)
- Ten PRs are merged upstream; their markers were removed in Lite commit `35a7cfa7e` and the files taken from upstream. Report: `audit/sync-upstream-report-2026-12-08-0859.md`.
- #6985, #7009 and #6983 were merged with a newer head than the one applied (`0c179b26d`, `c1cc59f47`, `9534be0ea`); the differences are listed in the report. The #6983 schema is identical.
- #6895 is still open, head unchanged (`b59be56ec`); marker kept.

### Sync 2026-12-10 (upstream `8e098c9c3`)
- #6895 is still open: head unchanged (`b59be56ec`, `refs/pull/6895/head`), not an ancestor of `8e098c9c3`, no merge commit in `cc2d22cd3..8e098c9c3`. Marker kept at `ehandlers/plugin_class.php:3016`. Upstream changed the file only in `manage_search()` (`8b4ba48b4`), far from the marker; clean merge. Report: `audit/sync-upstream-report-2026-12-10-0603.md`.
