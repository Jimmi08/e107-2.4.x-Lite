# Sync report (round 6) — e107-2.4.x-Lite ← e107inc/e107 master

## Baseline

| | |
|---|---|
| Lite `main` HEAD | `9a25ba8e80f81bc56843e6526f1363318ddd7e46` (2026-12-05T08:15:55+00:00, "audit: PR #7035 updated to ecf374c3, dashboard guard, report 2026-12-05-0815") — as expected |
| Upstream `master` (new baseline) | `cc2d22cd3d31c9b509126e69002d82ce84ba1ac3` (2026-12-08T20:20:00+13:00) |
| Previous baseline | `917397200095fd477a4f2a0f30f622e659645c3f` — report `audit/sync-upstream-report-2026-12-03-0938.md`; an ancestor of the new baseline |
| Branch | `sync-upstream-2026-12-08` (created from `main`) |
| Version note | `eadmin/ver.php` stays `2.4.0.8 (git)`; 2.4.0.8 was never released (§7.1). |

Rules: the same as in round 5. Files were processed with a 3-way merge (base = previous upstream `917397200`, ours =
Lite, theirs = new upstream `cc2d22cd3`). An unmarked file equal to the previous upstream version was replaced. No added
line of the synced code carries an `e107_*` directory literal (checked on every directory diff).

As in rounds 3 and 5, each STOP was left untouched (one-sided files neither added nor deleted) and everything else was
processed and committed. The instructions came in a second step; each resolution is a separate commit (see the STOP
table). All seven STOPs are closed.

Between `942eaa0a0` and `e39940035` the branch did not run: the synced code calls `e107::getOutboundGate()` →
`\e107\Outbound\Gate` on every admin page (`ecore/shortcodes/batch/admin_shortcodes.php:124`, `:1994`,
`eadmin/boot.php:93`). Resolved by STOP 1.

### Commits

| Commit | Scope |
|---|---|
| `35a7cfa7e` | lite: drop upstream PR markers, PRs merged upstream |
| `b7d4ea75b` | sync(elanguages): align with upstream master cc2d22cd3 |
| `942eaa0a0` | sync(ehandlers): align with upstream master cc2d22cd3 |
| `9ed8945d3` | sync(eadmin): align with upstream master cc2d22cd3 |
| `3148feb74` | sync(eweb): align with upstream master cc2d22cd3 |
| `49ba43935` | sync(root): align with upstream master cc2d22cd3 |
| `9f978340a` | sync(ecore): align with upstream master cc2d22cd3 |
| `0f6b4c809` | sync(eplugins/chatbox_menu): align with upstream master cc2d22cd3 |
| `e281feba0` | sync(eplugins/download): align with upstream master cc2d22cd3 |
| `d0ecb80b9` | sync(eplugins/featurebox): align with upstream master cc2d22cd3 |
| `1f004f4d9` | sync(eplugins/forum): align with upstream master cc2d22cd3 |
| `fa0330510` | sync(eplugins/news): align with upstream master cc2d22cd3 |
| `48ec2ad7a` | sync(eplugins/tinymce4): align with upstream master cc2d22cd3 |
| `d6b7ae0bf` | audit: sync report round 6, PR registry |
| `e39940035` | sync(ehandlers): add 8 upstream-only files, drop ParseErrorTrait (STOP 1, 2) |
| `dce5eadc7` | sync(elanguages): add lan_privacy.php (STOP 3) |
| `3c5e9a714` | sync(eadmin): add privacy.php (STOP 4) |
| `547bb1a9c` | sync(eweb): delete settings.jquery.php as upstream (STOP 5) |
| `f274c0bcd` | sync(eplugins/tinymce4): add engines/hugerte (STOP 7) |
| `fb500a516` | audit: STOP resolutions (round 6) |
| (this commit) | audit: STOP 6 closed |

No commit for `ethemes/` (nothing to change), `eplugins/` plugins without a change, and `LICENSE` (unchanged upstream).

### STOPs

| # | Where | What | Instruction / resolution |
|---|---|---|---|
| 1 | `ehandlers/` | 8 upstream-only files, new in this range: `Admin/CustomFieldsForm.php`, `Outbound/{Answer,Attempts,Connectivity,Endpoints,Gate,Tier,UpdateCheck}.php` | add all 8 — `e39940035`, blob-identical to upstream |
| 2 | `ehandlers/Shims/Internal/ParseErrorTrait.php` | Lite-only: came with the applied head of #7009; the merged #7009 does not have it | delete — `e39940035` |
| 3 | `elanguages/English/admin/lan_privacy.php` | upstream-only, new | add — `dce5eadc7`, blob-identical |
| 4 | `eadmin/privacy.php` | upstream-only, new (Settings » Privacy) | add — `3c5e9a714`, blob-identical |
| 5 | `eweb/js/core/settings.jquery.php` | Lite-only: upstream deleted it (`bb7e54a01`) | delete — `547bb1a9c` |
| 6 | root `.gitattributes` + `eadmin/ver.php` | upstream-only new `.gitattributes`; upstream `ver.php` gained `$e107info['e107_commit'] = '$Format:%H %ct$';` | **closed — intentionally not ported**: the `e107_commit` line is not taken and `.gitattributes` is not added. Reason: `renderBuild()` (`ecore/shortcodes/batch/admin_shortcodes.php:1577`) links to `github.com/e107inc/e107/commit/<hash>`, which is wrong for Lite commits; without the line `readBuild()` stops at `isset()` (`:1511`) and only the version is shown. |
| 7 | `eplugins/tinymce4/engines/hugerte/` | 45 upstream-only files, new (vendored HugeRTE 1.0.15) | add all 45 — `f274c0bcd`, blob-identical, no markers |

Further instructions received with the resolutions:
- `privacy_tier`: the upstream default stays (`functional` when nothing is stored). Not added to
  `ecore/xml/default_install.xml`, no marker.
- The three decisions taken during the run are accepted: the `online/refused` alias not added
  (`eadmin/plugin.php`), the upstream changes under `//LITE-SKIP` in `includes/infopanel.php` /
  `includes/flexpanel.php` skipped, the `coreUpdateAvailable()` body taken below the unchanged marker.

**Admin load check after STOP 1 (by reading, plus a CLI load of the classes; no web request made):**
`e107::getOutboundGate()` (`ehandlers/e107_class.php:2009`) builds
`new \e107\Outbound\Gate(e107::getConfig(), new Endpoints($addresses), e107::getFile(), new Attempts(new \e107\Cache\Stamp(e_CACHE)))`.
`e107::autoload()` (`:6906`) passes a namespaced name to `autoload_namespaced()` (`:6989`), which maps `e107\X\Y` to
`e_HANDLER.'X/Y.php'`; `ehandlers/Outbound/{Gate,Endpoints,Attempts,Tier,Answer}.php` and `ehandlers/Cache/Stamp.php`
exist. `Endpoints::rows()` needs `eShims::strtoupper()` (`ehandlers/Shims/Internal/StrtoupperTrait.php:26`, present).
With no stored `privacy_tier`, `new Tier(null)` reads as `functional`. `ADMINFEED` / `ADDONFEED` are only read when
defined. Loading the eight class files in PHP 8.3 CLI and building `Tier` and `Endpoints` gave no error.

Details are in the directory sections.

## Upstream PRs (§7.0)

Verified against `cc2d22cd3` with `git merge-base --is-ancestor` and the merge commits. The result equals the table in
the task; no STOP.

| PR | Upstream state | Merge commit (date) | Head applied in Lite |
|---|---|---|---|
| #7028 | merged, same head | `061723ce3` (2026-12-07) | `04a54aa4b` — ancestor of `master` |
| #7007 | merged, same head | `86f712fda` (2026-12-07) | `405c35072` — ancestor |
| #7016 | merged, same head | `99430be2f` (2026-12-07) | `a23d58b1f` — ancestor |
| #7022 | merged, same head | `2b3aaed41` (2026-12-07) | `75bbd2708` — ancestor |
| #6976 | merged, same head | `6494151de` (2026-12-07) | `af85f2c45` — ancestor |
| #6973 | merged, same head | `f304ca81a` (2026-12-07) | `8020e0616` — ancestor |
| #7035 | merged, same head (contains #7031, no merge commit of its own) | `19a1939f9` (2026-12-07) | `ecf374c31` — ancestor |
| #6985 | merged with a newer head `0c179b26d` | `9d0a6426a` (2026-12-08) | `a1edce4cc` — not an ancestor |
| #7009 | merged with a newer head `c1cc59f47` | `06b7ea342` (2026-12-07) | `a51156732` — not an ancestor |
| #6983 | merged with a newer head `9534be0ea` | `14e84d893` (2026-12-08) | `917a92cf9` — not an ancestor |
| #6895 | **still open**, head unchanged `b59be56ec` (`refs/pull/6895/head`) | — | marker kept |

### Markers removed (commit `35a7cfa7e`), file:line in `main`

143 marker lines (139 php/js/css, 4 xml) in 46 files; marker lines only, no code line changed.

- **#7016** (10): `class2.php`:451; `eadmin/db.php`:185, 214, 383, 856, 892, 933, 964, 972; `elanguages/English/admin/lan_db.php`:147
- **#7035** (42): `class2.php`:1039, 1086; `eadmin/admin.php`:58, 102; `eadmin/auth.php`:27; `eadmin/boot.php`:285; `eadmin/footer.php`:116; `eadmin/header.php`:565; `eadmin/theme.php`:409, 893, 954; `ecore/shortcodes/batch/admin_shortcodes.php`:1991; `ehandlers/e107_class.php`:1898, 1904, 1916, 3313, 3323, 3333, 3391, 3413, 3425, 3441, 3727, 3755; `ehandlers/e_render_class.php`:37, 90; `ehandlers/js_manager.php`:2103; `ehandlers/library_manager.php`:1735, 2062; `ehandlers/sitelinks_class.php`:1406; `ehandlers/theme_handler.php`:81, 208, 255, 1330, 1481, 2207, 2494, 2502, 3156, 3161; `elanguages/English/admin/lan_theme.php`:123; `ethemes/bootstrap3/admin_theme.php`:23
- **#7022** (18): `class2.php`:1777; `ehandlers/application.php`:35, 132, 153, 156, 160, 227, 243, 316, 329; `ehandlers/iphandler_class.php`:396, 404, 438, 446; `ehandlers/online_class.php`:320, 326; `eplugins/rss_menu/e_url.php`:25, 34
- **#7009** (21): `eadmin/lancheck.php`:351, 768, 856, 1160, 1185, 1200, 1205, 1213, 1222, 1343, 1515, 1571, 1589, 1604, 1609, 1620, 1632; `ehandlers/Shims/Internal/ParseErrorTrait.php`:12; `ehandlers/Shims/InternalShimsTrait.php`:20; `elanguages/English/admin/lan_lancheck.php`:20, 50
- **#6985** (2): `eadmin/newspost.php`:145, 152
- **#7007** (6): `eadmin/users.php`:848, 2465; `ehandlers/user_handler.php`:2841, 2858, 2889, 2945
- **#6976** (23): `ecore/controllers/system/error.php`:51, 60; `ecore/dispatch.php`:16; `ecore/route_table.php`:12; `ecore/routes.php`:17, 40; `ehandlers/Routing/Route.php`:29, 41, 58, 95; `ehandlers/Routing/RouteMatch.php`:15; `ehandlers/Routing/RouteTable.php`:62; `ehandlers/System/ErrorPage.php`:10; `ehandlers/application.php`:388, 503, 510, 577, 582, 738, 745, 751, 755, 3355
- **#6973** (4): `ehandlers/js_manager.php`:1730; `eplugins/tinymce4/e_footer.php`:34; `eplugins/tinymce4/plugin.xml`:2, 5
- **#6983** (13): `eplugins/featurebox/admin_config.php`:65, 80, 169, 182, 260, 295, 324, 351, 367; `eplugins/featurebox/featurebox_setup.php`:105; `eplugins/featurebox/includes/item.php`:121; `eplugins/featurebox/languages/English_admin_featurebox.php`:49; `eplugins/featurebox/plugin.xml`:3
- **#7028** (4): `eplugins/page/e_related.php`:46, 50, 54; `eplugins/page/plugin.xml`:2

### Merged version vs the head Lite applied

- **#6985** — no difference. The PR was rebased only (base `3cd24355e` → `b1430e091`); its patch to
  `e107_admin/newspost.php` is line-for-line the same.
- **#7009** — the merged PR no longer adds the shim:
  - `e107_handlers/Shims/Internal/ParseErrorTrait.php` — not part of the merged version (→ STOP 2);
  - `e107_handlers/Shims/InternalShimsTrait.php` — the `use Internal\ParseErrorTrait;` line is gone; the file equals
    the previous baseline. Lite's copy was replaced with upstream's;
  - `e107_admin/lancheck.php` — carries the parse-error handling itself (+47 / −5 lines against the applied head);
  - `e107_languages/English/admin/lan_lancheck.php` — unchanged.
- **#6983** — a second commit in the PR (`c9dc7ebd4` "refactor(admin): lift cpage's custom-field form wiring into a
  trait"):
  - new `e107_handlers/Admin/CustomFieldsForm.php` (trait, → STOP 1);
  - `e107_admin/cpage.php` — uses the trait;
  - `e107_plugins/featurebox/admin_config.php` — uses the trait (`useCustomFields()`, `customFieldsReload()`,
    `answerCustomFieldsReload()`, `showCustomFields()`); its own `sendCustomFieldsTab()` and the body of
    `initCustomFields()` are gone (+16 / −89 lines);
  - **schema: identical.** `featurebox_sql.php`, `featurebox_setup.php` and `plugin.xml` (version `1.3`,
    date `2026-11-27`, `installRequired="true"`) of the applied head and of merged `master` are byte-identical:
    `fb_fields mediumtext`, `fb_category_fields mediumtext`, the same upgrade step. No STOP.
  - `includes/item.php`, `languages/English_admin_featurebox.php` — unchanged.
- **#6895** — still open, head unchanged. Marker kept at `ehandlers/plugin_class.php:3028`. Upstream changed the file
  only at `@@ -5048` (3 added lines), far from the marker; clean merge.

### Dependent Lite commits (kept)

`ethemes/backend/admin_theme.php` (core loads the admin skin) and the dashboard guard in
`eadmin/includes/dashboard.php` are unchanged against `main`. The three old Lite markers replaced by #7035
(`auth.php`, `header.php`, `admin_shortcodes.php`) stay removed.

### Upstream commit range `917397200..cc2d22cd3` (226 commits)

<details><summary>226 commits (short SHA, commit date, subject)</summary>

| Commit | Date | Subject |
|---|---|---|
| `cc2d22cd3` | 2026-12-08 | Merge pull request #7155 from e107inc/e107help/6966 |
| `377c49db1` | 2026-12-08 | Merge pull request #7173 from e107inc/e107help/7085 |
| `fd449e6c2` | 2026-12-08 | Merge pull request #7175 from e107inc/e107help/7087-readback |
| `62cca72de` | 2026-12-08 | Merge pull request #7187 from e107inc/e107help/linkstyle-shortcode-keeps-the-style-name-a-string |
| `31d263530` | 2026-12-08 | Merge pull request #7166 from e107inc/e107help/7072 |
| `680c0707c` | 2026-12-08 | Merge pull request #7165 from e107inc/e107help/6990 |
| `add825bb7` | 2026-12-08 | Merge pull request #7164 from e107inc/e107help/6989 |
| `2fc1cc267` | 2026-12-08 | Merge pull request #7156 from e107inc/e107help/6676 |
| `2e3b3f2e7` | 2026-12-08 | Merge pull request #7152 from e107inc/e107help/6678 |
| `3cae5ae99` | 2026-12-08 | Merge pull request #7190 from e107inc/e107help/v2314-bc-aliases |
| `6dc9259be` | 2026-12-08 | Merge pull request #7178 from e107inc/e107help/6557-narrow-guard |
| `1b749b192` | 2026-12-08 | Merge pull request #7172 from e107inc/e107help/7014 |
| `f0319bc6a` | 2026-12-08 | Merge pull request #7171 from e107inc/e107help/7093 |
| `2bc2622e2` | 2026-12-08 | Merge pull request #7146 from e107inc/e107help/6939 |
| `2daa650f3` | 2026-12-08 | Merge pull request #7144 from e107inc/e107help/6667 |
| `64b6f3ff5` | 2026-12-08 | Merge pull request #7141 from e107inc/e107help/6651 |
| `d334d90e7` | 2026-12-08 | Merge pull request #7148 from e107inc/e107help/6767 |
| `0e1542183` | 2026-12-08 | Merge pull request #7147 from e107inc/e107help/6937 |
| `d5e788cd5` | 2026-12-08 | Merge pull request #7150 from e107inc/e107help/6804 |
| `072bba06d` | 2026-12-08 | Merge pull request #7140 from e107inc/e107help/6648 |
| `018b5d8f3` | 2026-12-08 | Merge pull request #7116 from e107inc/e107help/6958 |
| `3f95729ed` | 2026-12-08 | Merge pull request #7131 from e107inc/e107help/7037 |
| `74fa94de1` | 2026-12-08 | Merge pull request #7125 from e107inc/e107help/7025 |
| `f21c0c01c` | 2026-12-08 | Merge pull request #7123 from e107inc/e107help/6994 |
| `59b350598` | 2026-12-08 | Merge pull request #7138 from e107inc/e107help/7036 |
| `d5678c350` | 2026-12-08 | Merge pull request #7136 from e107inc/e107help/7000 |
| `c74e7b5bf` | 2026-12-08 | Merge pull request #7133 from e107inc/e107help/6944 |
| `4fd1cfea9` | 2026-12-08 | Merge pull request #7128 from e107inc/e107help/7034 |
| `0d6d1e5f9` | 2026-12-07 | fix(alt_auth): build LDAP and RADIUS without warnings before setup |
| `07b41c1fd` | 2026-12-07 | fix(alt_auth): give each method's login class a name of its own |
| `4a5b5143d` | 2026-12-07 | fix(source): restore e_theme_layout_parser::resolveConstant() as deprecated |
| `342a3098e` | 2026-12-07 | fix(admin): hold a Save only for a marked field, and show that field |
| `1a6a1a257` | 2026-12-07 | fix(theme): read the current theme's theme.xml again once it changes |
| `62a6aaa62` | 2026-12-07 | feat(router): read spare parameters back from the address of a rule ending in an asterisk |
| `22db2340e` | 2026-12-07 | fix(db): keep Convert to UTF-8 to the site's own tables |
| `721db1e0d` | 2026-12-07 | fix(form): list related items that carry no date |
| `c5a59dee3` | 2026-12-07 | fix(alt_auth): give each settings read on the method pages a default |
| `1cb329bff` | 2026-12-07 | fix(shortcodes): keep the style name a string when {LINKSTYLE} has no parameter |
| `5f3e7d732` | 2026-12-08 | Merge pull request #7189 from e107inc/e107help/master-tinymce4-root-line-break |
| `dadbdf402` | 2026-12-07 | test(tinymce4): expect no external_plugins call for a blank template root |
| `44b23bc7c` | 2026-12-08 | Merge pull request #7126 from e107inc/e107help/6982 |
| `7eebe6bc1` | 2026-12-08 | Merge pull request #7118 from e107inc/e107help/6972 |
| `0cbd5e7cc` | 2026-12-08 | Merge pull request #7117 from e107inc/e107help/6314-guard |
| `2b46d7fd1` | 2026-12-08 | Merge pull request #7115 from e107inc/e107help/5918-admin-log |
| `577902cb7` | 2026-12-08 | Merge pull request #7113 from e107inc/e107help/6587 |
| `7aacf1169` | 2026-12-08 | Merge pull request #7111 from e107inc/e107help/6424-faqs |
| `f84297695` | 2026-12-08 | Merge pull request #7107 from e107inc/e107help/5295 |
| `c7353101a` | 2026-12-08 | Merge pull request #7104 from e107inc/e107help/6606 |
| `be35feaae` | 2026-12-08 | Merge pull request #7099 from e107inc/e107help/5602-rmtree |
| `13f98ee31` | 2026-12-08 | Merge pull request #7108 from e107inc/e107help/6805 |
| `faf24ecb6` | 2026-12-08 | Merge pull request #7098 from e107inc/e107help/5689-harness |
| `4c010a2a5` | 2026-12-08 | Merge pull request #7095 from e107inc/e107help/5553 |
| `0b52345c9` | 2026-12-08 | Merge pull request #7091 from e107inc/e107help/5591 |
| `995a88887` | 2026-12-08 | Merge pull request #7089 from e107inc/e107help/7086 |
| `ff289369a` | 2026-12-08 | Merge pull request #7084 from e107inc/e107help/6066 |
| `4bf1288d6` | 2026-12-08 | Merge pull request #7097 from e107inc/e107help/5602 |
| `0af2252e9` | 2026-12-08 | Merge pull request #7083 from e107inc/e107help/5185 |
| `e63745e60` | 2026-12-08 | Merge pull request #7075 from e107inc/e107help/7060 |
| `f25dc3e83` | 2026-12-08 | Merge pull request #7081 from e107inc/e107help/5536 |
| `113b4f684` | 2026-12-08 | Merge pull request #7073 from e107inc/e107help/5135 |
| `e4d2f4c19` | 2026-12-08 | Merge pull request #7079 from e107inc/e107help/5418 |
| `3633f2e08` | 2026-12-08 | Merge pull request #7071 from e107inc/e107help/6752-index-missing-script |
| `8f0672fd1` | 2026-12-08 | Merge pull request #7065 from e107inc/e107help/5157 |
| `f3510d8fd` | 2026-12-08 | Merge pull request #7070 from e107inc/e107help/5128 |
| `d9e149290` | 2026-12-08 | Merge pull request #7064 from e107inc/e107help/5223 |
| `feb57f33e` | 2026-12-08 | Merge pull request #7066 from e107inc/e107help/5192 |
| `eac109fda` | 2026-12-08 | Merge pull request #7058 from e107inc/e107help/xml-import-leaves-pref-logging-as-it-found-it |
| `73fe3f844` | 2026-12-08 | Merge pull request #7062 from e107inc/e107help/5139 |
| `14e84d893` | 2026-12-08 | Merge pull request #6983 from e107inc/e107help/6093 |
| `9d0a6426a` | 2026-12-08 | Merge pull request #6985 from e107inc/e107help/6738 |
| `b211ab739` | 2026-12-08 | Merge pull request #7162 from e107inc/e107help/tinymce4-empty-template-element |
| `2e0a6b2fc` | 2026-12-08 | Merge pull request #7161 from e107inc/e107help/5689-3a |
| `b9e47e260` | 2026-12-08 | Merge pull request #7142 from e107inc/e107help/6752-access-recording |
| `0b9d47664` | 2026-12-08 | Merge pull request #7145 from e107inc/e107help/6965 |
| `3e169fdfe` | 2026-12-08 | Merge pull request #7143 from e107inc/e107help/7087 |
| `417ce8030` | 2026-12-07 | fix(prefs): show the front end's library version beside core's |
| `02f720c82` | 2026-12-07 | fix(plugin): fire the uninstall event for a legacy plugin.php plugin too |
| `aff1a7023` | 2026-12-07 | Merge pull request #7177 from e107inc/e107help/5687-installer |
| `9534be0ea` | 2026-12-07 | feat(featurebox): custom fields per item, defined on the category |
| `c9dc7ebd4` | 2026-12-07 | refactor(admin): lift cpage's custom-field form wiring into a trait |
| `b58b8f0db` | 2026-12-08 | Merge pull request #7069 from e107inc/e107help/5687-gate |
| `5feb692a1` | 2026-12-07 | fix(fpw): define LAN_112 wherever the password reset language file loads |
| `ccf873b15` | 2026-12-07 | fix(import): delete the retired HTML provider when the plugin upgrades |
| `af82325b2` | 2026-12-07 | fix(admin): keep Help's topic highlighted alone and across a reload |
| `ab1e3a5ea` | 2026-12-07 | feat(users): give the account-activated mail its own email template key |
| `cc1cac32a` | 2026-12-07 | fix(theme): read a field declaration's title through isset() in renderThemeConfig() |
| `08ccbd7a3` | 2026-12-07 | refactor(tinymce4): write the key comparison for external_plugins once |
| `e5860eb66` | 2026-12-07 | test(tinymce4): hold how getExternalPlugins() is called for root text |
| `4cc839e5c` | 2026-12-07 | test(tinymce4): keep the engine tests clear of a leaked XML filter |
| `e2ffd681a` | 2026-12-07 | fix(admin-ui): archive a list delete only once the page agrees to it |
| `c0e4119e0` | 2026-12-07 | test(tinymce4): clear a filter left on the shared XML parser |
| `d2fddd944` | 2026-12-07 | fix(library): report a missing library without an admin-only phrase |
| `338a4ccde` | 2026-12-07 | fix(library): check a library's folder after the admin-area reset |
| `37a9ba6fc` | 2026-12-07 | feat(install): let the unattended installer take the privacy tier |
| `e9f292af5` | 2026-12-07 | feat(install): ask a fresh install for its privacy tier |
| `46d92f8e1` | 2026-12-07 | refactor(privacy): keep the tiers an administrator is offered on Tier |
| `04b5f79aa` | 2026-12-07 | test(privacy): test the connection as an administrator would |
| `b0a6f5dd4` | 2026-12-07 | feat(privacy): test the connection to e107.org from the Privacy page |
| `3311da6e3` | 2026-12-07 | feat(privacy): say on the Privacy page how e107.org was last reached |
| `1b53e83eb` | 2026-12-07 | fix(ranks): give no level rank when the rank table has no level rows |
| `9e454e949` | 2026-12-07 | fix(forum): rank top posters by level, not by the viewer's moderator flag |
| `f0212825e` | 2026-12-07 | fix(db): read FOUND_ROWS() only after a statement that succeeded |
| `0bf2362fa` | 2026-12-07 | fix(tinymce4): treat an empty editor template element as absent |
| `52a0dbb2c` | 2026-12-07 | fix(search): keep every row a MySQL-sorted search matched |
| `3f347b98e` | 2026-12-07 | refactor(privacy): give the update check's request a home of its own |
| `61854c3a3` | 2026-12-07 | fix(import): carry a WordPress post's comment setting the right way round |
| `16021202f` | 2026-12-07 | fix(import): declare and default the WordPress importer's news author |
| `caf111f7f` | 2026-12-07 | fix(poll): count only approved comments on a poll |
| `3ad253e7e` | 2026-12-07 | fix(poll): sum only the votes a poll has options for |
| `58aa1ee35` | 2026-12-07 | fix(import): remove the HTML provider, which never imported |
| `f3c20f45a` | 2026-12-07 | fix: stop comment, mailout and chatbox counters below zero without error 1690 |
| `cfac75b7e` | 2026-12-07 | fix(router): carry spare parameters in the address of a rule ending in an asterisk |
| `205b33da1` | 2026-12-07 | feat(tinymce4): render the editor configuration in the engine's dialect |
| `39d507083` | 2026-12-07 | test(tinymce4): hold the editor configuration to what TinyMCE 4 was given |
| `346e764b9` | 2026-12-07 | test(access): record what the site-wide access modes answer on index.php |
| `1f5ce6f8c` | 2026-12-07 | fix(search): score relevance against the keywords as typed |
| `7905000ea` | 2026-12-07 | fix(forum): count the active topics the visitor may read |
| `9a513e91d` | 2026-12-07 | fix(thumb): open thumb.php's own buffer before the config include |
| `e4001d2e8` | 2026-12-07 | fix(class2): boot through connect() and database(), not the deprecated shims |
| `08fcf54a3` | 2026-12-07 | fix(users): let renderEmail() read the site theme's email entries |
| `272ac2c95` | 2026-12-07 | fix(upload): name the file that was picked when an upload is refused |
| `8dcc734c4` | 2026-12-07 | fix(banlist): give each import upload a name no other request can pick |
| `08134f20a` | 2026-12-07 | fix(banlist): post the import form to the page that imports |
| `2b207a29f` | 2026-12-07 | test(acceptance): give the site its upload list from one helper |
| `7b9936e32` | 2026-12-07 | fix(templates): give each theme folder a registry slot of its own |
| `bb3c4b72e` | 2026-12-07 | fix(js): guard the behaviours that filtered with .one() by .once() |
| `6c833406f` | 2026-12-07 | fix(js): bind each e-ajax element once however often behaviours attach |
| `286419fa9` | 2026-12-07 | test(privacy): drive the Privacy page as an administrator would |
| `527edcda8` | 2026-12-07 | feat(privacy): load the pictures e107.org names without a referrer |
| `77672eb23` | 2026-12-07 | feat(privacy): add the Privacy page under Settings |
| `e61526c16` | 2026-12-07 | fix(mail): read the sitetheme pref for {THEME} in email templates |
| `7c61fdc6a` | 2026-12-07 | feat(privacy): hold what e107 asks unprompted to its switch |
| `ac1ac728e` | 2026-12-07 | feat(privacy): let the gate say what e107 may ask unprompted |
| `7468b300e` | 2026-12-07 | test(download): seed download rows through one helper |
| `5039beabc` | 2026-12-07 | fix(download): keep a thumbnail the edit form did not show |
| `36680fccd` | 2026-12-08 | Merge pull request #7092 from e107inc/e107help/5689-3b-vendor |
| `eb16fcf4b` | 2026-12-07 | fix(news): offer a thumbnail picture thumb.php accepts in og:image |
| `af68c3ec7` | 2026-12-07 | fix(form): let a counted textarea's length pattern accept line breaks |
| `352213ef9` | 2026-12-07 | fix(db_verify): report a missing table without undefined-key warnings |
| `e9bc0712c` | 2026-12-07 | test(conventions): fail a unit test that starts a process and names class2.php |
| `aed50b0a6` | 2026-12-07 | test(tokens): read a function or method call in one place |
| `011103584` | 2026-12-07 | fix(admin-log): skip the log page's own visit wherever the admin area is |
| `414fe1092` | 2026-12-07 | fix(faqs): read the asking class once, with the plugin's own default, in sc_faq_submit_question() |
| `1d3dcc88f` | 2026-12-07 | fix(download): read the mirror page's row as the item page does, and request the mirror through request.php |
| `23188c335` | 2026-12-07 | fix(request): remove the remaining prose-refusing string matches from filter_request() |
| `eedd19543` | 2026-12-07 | fix(file): remove a link given to removeDir() rather than empty its target |
| `6ac4463e1` | 2026-12-07 | fix(media): file a PNG as an icon only when a side is that size |
| `8780e8096` | 2026-12-07 | fix(file): keep rmtree() walking past an entry named 0 |
| `898fb6e29` | 2026-12-07 | fix(file): remove a symlink rather than its target in rmtree() and drop removed files from OPcache |
| `0c179b26d` | 2026-12-07 | fix(news): remove the news category Manager field that nothing reads |
| `401e753e7` | 2026-12-07 | fix(harness): read a fixture's plain-text answer as text in a browser |
| `65550fb98` | 2026-12-07 | refactor(tests): run every fixture's probe through the probe module |
| `811fd7c07` | 2026-12-07 | test(webdriver): give the admin news form a helper of its own |
| `4efbc51bc` | 2026-12-07 | feat(plugin): delete the files of a plugin that is not installed from the plugin manager |
| `32657ba7a` | 2026-12-07 | fix(admin): send a member who signs in on the admin form to the front page |
| `83a2f9213` | 2026-12-07 | test(tinymce4): hold the vendored HugeRTE files to a manifest |
| `e5a91871b` | 2026-12-07 | chore(tinymce4): vendor HugeRTE 1.0.15 |
| `9ce975caa` | 2026-12-07 | fix(contact): define the legacy LANCONTACT_* names wherever the contact language file loads |
| `b0a44b6d0` | 2026-12-07 | test(admin-ui): stop declaring cdnjs for the admin news form |
| `d10979268` | 2026-12-07 | fix(router): route an address that goes on past a rule ending in an asterisk |
| `034b90edc` | 2026-12-07 | feat(privacy): route every request to the e107 project through the gate |
| `2e9e23c29` | 2026-12-07 | feat(privacy): add the outbound gate and the privacy tier it reads |
| `f8d9ec1a2` | 2026-12-07 | feat(file): let a request neither send nor keep cookies |
| `919477326` | 2026-12-07 | fix(bbcode): keep a local image src that is not a thumbnail URL |
| `b17ab3185` | 2026-12-07 | feat(db): record each Sync with Github run in the admin log |
| `d475723f1` | 2026-12-07 | feat(admin): name the commit a git checkout is on in the build line |
| `b61636b03` | 2026-12-07 | feat(admin): name the build in the admin footer from a stamp git writes |
| `981237f95` | 2026-12-07 | docs(_blank): say when an e_parse addon is constructed |
| `90f870480` | 2026-12-07 | fix(user): read the body renderEmail() just set for its preview field |
| `abe77f501` | 2026-12-07 | fix(router): answer a route parameter that is a list with the not-found route |
| `0a2fff1e8` | 2026-12-07 | feat(gsitemap): drop an uninstalled plugin's sitemap links |
| `3411cf09e` | 2026-12-07 | fix(js): define SyncWithServerTime() in all.jquery.js again |
| `20bdf21a1` | 2026-12-07 | refactor(index): drop the missing-script check the front controller makes first |
| `5d04aed27` | 2026-12-07 | test(eFront): record a missing legacy script named before the dispatch |
| `e53859d97` | 2026-12-07 | feat(theme): restore the seven theme categories commented out in 2021 |
| `bb7e54a01` | 2026-12-07 | refactor(js): remove the e_JS_DEFER defer-everything experiment |
| `838399e0e` | 2026-12-07 | refactor(user): build the account activation address in one place |
| `6b34c9bcd` | 2026-12-07 | fix(prefs): show the front end's library path beside core's |
| `30a52f14f` | 2026-12-07 | fix(nextprev): close the legacy pager's wrapper span |
| `2f3dc809b` | 2026-12-07 | fix(xml): leave an imported preference set's logging as the import found it |
| `db0f76d48` | 2026-12-07 | feat(pref): save a preference set without the admin log row, leaving nologs as it was |
| `b1430e091` | 2026-12-08 | Merge pull request #7056 from e107inc/e107help/users-edit-perms-only-from-the-permission-table |
| `2b9c42915` | 2026-12-08 | Merge pull request #7048 from e107inc/e107help/7047 |
| `0666aab29` | 2026-12-07 | refactor(lancheck): read a pack's locale codes through the same reader |
| `e8d6f0186` | 2026-12-07 | fix(lancheck): read language files through PhraseFile, as the loader does |
| `1c53938af` | 2026-12-07 | refactor(language): read the locales a language file's setlocale() names |
| `cf514e6cc` | 2026-12-07 | fix(language): read a phrase declared with const, as PHP defines it |
| `595460ce0` | 2026-12-08 | Merge pull request #7050 from e107inc/e107help/guarded-custom-overlay-keeps-its-phrases |
| `a7c88a7df` | 2026-12-07 | fix(users): take an edit's admin permissions from the permission table alone |
| `921a317ec` | 2026-12-08 | Merge pull request #7052 from e107inc/e107help/source-cache-has-its-own-folder-and-clear |
| `22c2ceea4` | 2026-12-08 | Merge pull request #7054 from e107inc/e107help/cron-test-email-prints-the-last-error-without-its-trace |
| `709797e85` | 2026-12-07 | fix(cron): mail the last error without its stack trace |
| `0e3aea288` | 2026-12-07 | feat(cache): give the source code cache its own folder and clear |
| `afea2a8d6` | 2026-12-07 | fix(language): leave a guarded _custom overlay the phrases it defines |
| `0a3d13b23` | 2026-12-07 | fix(language): load the admin language's _custom overlay its phrases wait for |
| `06b7ea342` | 2026-12-07 | Merge pull request #7009 from e107inc/e107help/6816 |
| `1e30fb1f0` | 2026-12-07 | Merge pull request #7043 from e107inc/e107help/7042 |
| `c1cc59f47` | 2026-12-07 | fix(lancheck): report a language file PHP cannot parse |
| `19a1939f9` | 2026-12-07 | Merge pull request #7035 from e107inc/e107help/5521 |
| `f304ca81a` | 2026-12-07 | Merge pull request #6973 from e107inc/e107help/5689-1 |
| `6494151de` | 2026-12-07 | Merge pull request #6976 from e107inc/e107help/6752-error-route |
| `86f712fda` | 2026-12-07 | Merge pull request #7007 from e107inc/e107help/6808 |
| `99430be2f` | 2026-12-07 | Merge pull request #7016 from e107inc/e107help/6860 |
| `2b3aaed41` | 2026-12-07 | Merge pull request #7022 from e107inc/e107help/6910 |
| `061723ce3` | 2026-12-07 | Merge pull request #7028 from e107inc/e107help/6758 |
| `fd9da78cf` | 2026-12-05 | fix(admin): clear the router cache on Empty all and on a preference import |
| `ecf374c31` | 2026-12-05 | feat(admin): let the admin theme override the admin templates from its templates/ folder |
| `9314a7030` | 2026-12-05 | feat(admin): let a theme with an admin side be the admin theme |
| `75bbd2708` | 2026-12-04 | fix(online): leave the SEF feed out of flood counting, and answer 429 and 403 |
| `04a54aa4b` | 2026-11-27 | feat(page): fall back to the Meta image for related pages with no menu image |
| `e90854a07` | 2026-11-27 | fix(page): stop the related pages list creating a dynamic property |
| `f545e7fd0` | 2026-11-27 | test: share planting custom pages |
| `fb819bf68` | 2026-11-27 | test: share adding a column the suite's database lacks |
| `405c35072` | 2026-11-27 | fix(perms): pass an empty code for any admin and save one perm format |
| `a23d58b1f` | 2026-11-27 | feat(ssl): ask browsers to upgrade http:// subresources under Use SSL only |
| `5fad7f995` | 2026-11-27 | feat(db): list content that still embeds the site's own http:// address |
| `af85f2c45` | 2026-11-27 | fix(front): answer a legacy route whose script is missing with the not-found page |
| `a9deb1d4a` | 2026-11-27 | fix(front): answer a failed dispatch with an error page and its status |
| `e0b75c2a4` | 2026-11-27 | feat(error): put the error pages on the route table |
| `a27ba1554` | 2026-11-27 | feat(routing): let a route have no address and be taken by name |
| `f6e2ca38d` | 2026-11-27 | refactor(routing): compose the core route table in one file |
| `8020e0616` | 2026-11-27 | feat(tinymce4): serve the editor engine from the site |
| `3f52d00e2` | 2026-11-27 | fix(js): keep the editor engine out of the combined script file |
| `e470caa8b` | 2026-11-27 | test(harness): let e107 write its combined script and style files |
| `3bc9a3d24` | 2026-11-27 | test(tinymce4): hold the vendored engine to a manifest of its files |
| `9db9531f2` | 2026-11-27 | chore(tinymce4): vendor TinyMCE 4.9.11 |

</details>

---

## 1. elanguages/ (← e107_languages/)

- **One-sided files — STOP 3:** upstream-only `English/admin/lan_privacy.php` (new, `77672eb23`). Used by
  `e107_admin/privacy.php` (STOP 4) and by upstream `install.php` (not taken). The synced Lite code does not include
  it; the `ADLAN_PRIVACY_*` phrases the synced code uses are in `lan_admin.php`. **Instruction: add** — `dce5eadc7`.
- **Replaced (unmarked), 6 files:** `English/admin/lan_admin.php`, `English/admin/lan_cache.php`,
  `English/admin/lan_log_messages.php`, `English/admin/lan_plugin.php`, `English/lan_installer.php`,
  `English/lan_library_manager.php`.
- Already equal to upstream after the marker removal (PR files): `English/admin/lan_db.php`, `lan_lancheck.php`,
  `lan_theme.php`.
- Merged around markers: none. Skipped no-target changes: none.

## 2. ehandlers/ (← e107_handlers/)

- **One-sided files — STOP 1 (upstream-only, new in this range):**

  | File | Used by (Lite, after this sync) |
  |---|---|
  | `Admin/CustomFieldsForm.php` | `eadmin/cpage.php`, `eplugins/featurebox/admin_config.php` |
  | `Outbound/Gate.php` | `ehandlers/e107_class.php:2009` (`e107::getOutboundGate()`), called from `eadmin/boot.php`, `db.php`, `includes/infopanel.php`, `lancheck.php`, `language.php`, `plugin.php`, `theme.php`, `ecore/shortcodes/batch/admin_shortcodes.php`, `ehandlers/Admin/DashboardFeed.php`, `e_marketplace.php` |
  | `Outbound/Endpoints.php` | the same callers (`Endpoints::UPDATE_CHECK`, `ADDON_CATALOGUE`, …), plus `ehandlers/file_class.php`, `theme_handler.php` |
  | `Outbound/UpdateCheck.php` | `ehandlers/e107_class.php` (`coreUpdateAvailable()`, behind Lite's `return false`), `e_upgrade_class.php`, `eadmin/includes/infopanel.php` |
  | `Outbound/Tier.php`, `Outbound/Answer.php`, `Outbound/Attempts.php` | used by `Outbound/Gate.php` (read in upstream: `Gate.php:79` builds a `Tier`); no direct caller found in Lite (grep only) |
  | `Outbound/Connectivity.php` | `e107_admin/privacy.php` only (STOP 4) |

  Without them every admin page ends in a fatal error (class not found). **Instruction: add all 8** — `e39940035`,
  `php -l` clean.
- **One-sided files — STOP 2:** Lite-only `Shims/Internal/ParseErrorTrait.php` (see #7009 above). No file uses the
  trait after this sync. **Instruction: delete** — `e39940035`.
- The six `search/*` files stay deleted (§7.3); not in upstream either.
- **Replaced (unmarked), 35 files:** `Admin/DashboardFeed.php`, `Cache/SourceDerived.php`,
  `Database/ConnectionTrait.php`, `Language/PhraseFile.php`, `Security/SealedToken.php`,
  `Shims/InternalShimsTrait.php`, `Source/LiteralReader.php`, `admin_log_class.php`, `admin_ui.php`,
  `application.php`, `bbcode_handler.php`, `cache_handler.php`, `cron_class.php`, `db_verify_class.php`,
  `e_db_pdo_class.php`, `e_marketplace.php`, `e_parse_class.php`, `e_ranks_class.php`, `e_signup_class.php`,
  `file_class.php`, `form_handler.php`, `js_manager.php`, `language_class.php`, `library_manager.php`, `mail.php`,
  `mysql_class.php`, `online_class.php`, `pref_class.php`, `search_class.php`, `sitelinks_class.php`,
  `theme_handler.php`, `theme_layout_parser.php`, `upload_handler.php`, `user_model.php`, `xml_class.php`.
  - `admin_log_class.php` carried one unmarked mapped literal (`'/eadmin/admin_log.php'`). Upstream removed that line
    (new `isViewingTheLogPage()` reads the admin path from `get_override_http('ADMIN')`), so the file is now
    byte-identical to upstream.
  - `application.php` (PR #7022, #6976): upstream is newer than the two applied heads together; replaced.
- Already equal to upstream after the marker removal: `Routing/Route.php`, `Routing/RouteMatch.php`,
  `Routing/RouteTable.php`, `System/ErrorPage.php`, `e_render_class.php`, `iphandler_class.php`, `user_handler.php`.
- `vendor/`: no upstream change.
- **Merged around markers:**
  - `e107_class.php` — one git conflict, in unmarked code: `$reg_path` in `getCoreTemplate()` (the #7035 line vs the
    newer `self::templateRegistryPath(…)`); upstream taken. **`coreUpdateAvailable()`:** upstream rewrote the body
    (`\e107\Outbound\UpdateCheck` instead of `loadXMLfile('https://e107.org/releases.php')`). The marker
    `// LITE MODIFICATION: no phone-home.` and its `return false;` (now `:7161–7162`) are unchanged and still the first
    statements; the upstream body below them is unreachable, as before. The file differs from upstream only by the
    mapped directory arrays, the two marker lines and the indentation of the two lines after them.
  - `plugin_class.php` — see #6895 above.
  - `media_class.php` — marker `:612` ("media_category ASC dropped from default") untouched; clean merge.
- **Marked, no upstream change:** `message_handler.php`.
- Skipped no-target changes: none.

## 3. eadmin/ (← e107_admin/)

- **One-sided files — STOP 4:** upstream-only `privacy.php` (new, `77672eb23` "add the Privacy page under Settings").
  The synced `ehandlers/sitelinks_class.php:1065` adds the admin menu entry `e_ADMIN_ABS.'privacy.php'`
  (permission `1`); until the file exists the link ends in a 404. It needs `Outbound/Connectivity.php`, `Tier.php`
  (STOP 1) and `lan_privacy.php` (STOP 3). **Instruction: add** — `3c5e9a714`, `php -l` clean.
- **One-sided files (decided in §7):** upstream-only `includes/{categories,classis,combo,compact,tabbed}.php` not
  added; Lite-only `includes/dashboard.php` kept (not synced).
- **Replaced (unmarked), 12 files:** `auth.php`, `boot.php`, `cache.php`, `comment.php`, `cpage.php`, `db.php`,
  `docs.php`, `lancheck.php`, `language.php`, `mailout.php`, `prefs.php`, `users.php`.
- Already equal to upstream after the marker removal: `footer.php`, `header.php`.
- **Merged around markers:**
  - `admin.php` — nothing left to take (the #7035 lines were already in). The `dashboard` whitelist marker
    (`:60–65`) is unchanged; revert condition not met (upstream still allows only `infopanel` / `flexpanel`).
    Differs from upstream only by the marker block.
  - `banlist.php` — markers `:107`, `:982` (`perPage = 100`) untouched.
  - `newspost.php` — the two `#84` markers (`:659`, `:696`) untouched.
  - `theme.php` — marker `:122` untouched.
  - `plugin.php` — taken: deleting the files of a plugin that is not installed (`beforeDelete()`,
    `whyFilesCannotBeDeleted()`, `afterDelete()`, `4efbc51bc`), the Outbound gate checks, `RefusedPage()`. Markers
    `:87`, `:104`, `:172`, `:888` untouched. One skipped change, see below.
  - `includes/infopanel.php` — taken: `$gate = e107::getOutboundGate();` and the gate test in front of the addon
    update check (`:93–95`). All 41 `//LITE-SKIP` lines and the two `//LITE MODIFICATION` lines unchanged.
- **§7.1:** `ver.php` kept, nothing taken. Upstream added `$e107info['e107_commit'] = '$Format:%H %ct$';` — **intentionally not ported**
  (STOP 6, closed; reason in the STOP table).
  The synced reader `admin_shortcodes::readBuild()` tests `isset($e107info['e107_commit'])` first (read, `:1491`).
- **Skipped no-target changes:**
  - `plugin.php` — upstream adds the menu alias `'online/refused' => 'online/grid'` next to the alias
    `'online/list'`, which Lite has commented out under `LITE MODIFICATION NOT NEEDED ON LIVE SITE`, as is the
    `online/grid` menu entry itself (`:88`). An alias to a disabled menu entry has no target; not added.
  - `includes/infopanel.php` — three upstream hunks change only code that is under `//LITE-SKIP`: the `$this->feeds`
    array (new keys `tab`, `caption`, `style`, `more`, `$gate` argument, `$more` with `ADMINFEEDMORE`),
    `renderFeedTabs()` with the new `renderNewsPanel()`, and `$text2 = $this->renderNewsPanel();`. Not applied; no
    line uncommented.
  - `includes/flexpanel.php` — the only upstream hunk (`$coreInfoPanelNews = $this->renderNewsPanel();`) is inside
    the `//LITE-SKIP` block. File unchanged.

## 4. eweb/ (← e107_web/)

- **One-sided files — STOP 5:** Lite-only `js/core/settings.jquery.php`; upstream deleted it in `bb7e54a01`. No file
  in Lite refers to `settings.jquery` (searched outside `audit/`). **Instruction: delete** — `547bb1a9c`.
- `js/chap_script.js` stays deleted (§7.3). Marked files: none.
- **Replaced (unmarked), 4 files:** `js/core/admin.jquery.css`, `js/core/admin.jquery.js`, `js/core/all.jquery.js`,
  `js/core/front.jquery.js`.

## 5. Root

- **One-sided files — STOP 6:** upstream-only `.gitattributes` (new). Its first line names `/e107_admin/ver.php`; in
  Lite it would have to read `/eadmin/ver.php`. **Instruction: intentionally not ported** (STOP 6 closed), together
  with the `e107_commit` line of `ver.php`. Reason: `renderBuild()` (`ecore/shortcodes/batch/admin_shortcodes.php:1577`) links to `github.com/e107inc/e107/commit/<hash>`, which is wrong for Lite commits; without the line `readBuild()` stops at `isset()` (`:1511`) and only the version is shown.
- **One-sided files (decided in §7):** upstream-only `.editorconfig`, `banner.php`, `composer.json`, `composer.lock`,
  `contact.php`, `download.php`, `email.php`, `gsitemap.php`, `online.php`, `print.php`, `request.php`, `search.php`,
  `submitnews.php`, `top.php`, `unsubscribe.php`, `upload.php` not added; Lite-only `README.sk.md`,
  `README_links.md`, `REGISTRY-RULES.md` kept. `README.md`, `.gitignore`, `e107.robots.txt` kept as in Lite
  (unchanged upstream). `LICENSE`: unchanged upstream. `.gitmodules`: in neither tree.
- **Replaced (unmarked), 3 files:** `fpw.php`, `index.php`, `signup.php`.
- **Merged (unmarked, directory mapping only):** `class2.php` — the two mapped defaults (`ehandlers/`, `eplugins/`,
  `:163`, `:168`) kept; no other difference to upstream.
- **Merged around markers:** `thumb.php` — the marked `$HANDLERS_DIRECTORY` line (`:139`) untouched.
- `userposts.php`, `page.php`, `e107.htaccess`: unchanged upstream.
- **§7.2 — `install.php`:** Lite version kept, nothing taken. Upstream changes since the previous baseline:
  - `2f3dc809b` fix(xml): leave an imported preference set's logging as the import found it — `nologs` is set once
    before the import; the old "Admin log fix" comment lines are removed.
  - `e9f292af5` feat(install): ask a fresh install for its privacy tier — `use e107\Outbound\Tier;`, includes
    `lan_privacy.php`, a new form row with the tier options, `privacyTiers()`, `offersPrivacyTier()`,
    `privacyTierOptions()`; the chosen tier is stored as the pref `privacy_tier`.
  - `37a9ba6fc` feat(install): let the unattended installer take the privacy tier — `offersPrivacyTier()` becomes
    public; the unattended install reads `$_GET['privacy_tier']` (default `functional`) and refuses an unknown value.

## 6. ecore/ (← e107_core/)

- **One-sided files decided in §7:** Lite-only `override/url/news/sef_url.php`,
  `override/url/usersettings/{index.html,sef_url.php,url.php}`,
  `templates/bootstrap5/{login,membersonly,signup,user}_template.php` kept; upstream-only
  `templates/bootstrap4/user_template.php` not ported; `shortcodes/batch/submitnews_shortcodes.php`,
  `templates/submitnews_template.php`, `shortcodes/single/{news_categories,news_category,newsfile,newsimage}.sc`,
  `templates/legacy/*` (5 files) pending, not added. `override/controllers/news/sef_url.php` not re-added. No other
  one-sided file.
- **Replaced (unmarked), 6 files:** `shortcodes/batch/user_shortcodes.php`, `shortcodes/single/linkstyle.sc`,
  `shortcodes/single/nextprev.php`, `templates/admin_template.php`, `templates/email_template.php`,
  `templates/footer_default.php`.
- Already equal to upstream after the marker removal: `controllers/system/error.php`, `dispatch.php`,
  `route_table.php`, `routes.php`.
- **Merged around markers:** `shortcodes/batch/admin_shortcodes.php` — upstream hunks taken (Outbound gate tests,
  `getBuild()` / `readBuild()`), clean merge. The whole-method marker of `sc_admin_logo()` (`:696`) and the external
  links marker with `if(false /* getperms('0') */)` (`:2398–2399`) are unchanged.
- **Marked, no upstream change:** `templates/admin_icons_template.php`, `xml/default_install.xml`,
  `shortcodes/batch/login_shortcodes.php`, `shortcodes/single/custom.php`.
- Skipped no-target changes: none.

## 7. ethemes/ (← e107_themes/)

- `_blank`, `voux`: skipped. `backend` (Lite-only): not synced. `ethemes/index.html`: kept.
- `bootstrap3`, `bootstrap5`: the only upstream change in this range is `bootstrap3/admin_theme.php` (#7035), which
  Lite already had; after the marker removal it is byte-identical. File lists identical to upstream; the only content
  differences are the two mapped `eadmin/admin.php` lines in `bootstrap3/install/install.xml` and
  `bootstrap5/install/install.xml` (as before). **Changed:** none. **Deleted:** none. **Added:** none. No commit.
- §7.7 checked in `main` before the run, all as described: `ethemes/backend/theme_shortcodes.php:274–276` (logout
  link with `e-token`), `admin_shortcodes.php` (`if(false /* getperms('0') */)`), `eadmin/includes/infopanel.php`
  (41 `//LITE-SKIP` lines, the same 41 after the run), `eadmin/admin.php` whitelist marker, `rss_menu/rss.php:533`,
  `:575`, `:723`, and the four Lite-only files (present, unchanged against `main`).

## 8. eplugins/ (← e107_plugins/)

### Plugins in both Lite and upstream

| Plugin | One-sided files | Result |
|---|---|---|
| chatbox_menu | none | Replaced (unmarked): `chat.php`, `plugin.xml` (1.1.1). |
| download | none | Replaced (unmarked): `download_shortcodes.php`, `handlers/download_class.php`, `includes/admin.php`, `plugin.xml`. `e_url.php`, `request.php`: unchanged upstream. |
| featurebox | none | Replaced: `admin_config.php` (merged #6983, needs STOP 1). The other five PR files were already equal to upstream. |
| forum | none | Replaced (unmarked): `forum_stats.php`, `plugin.xml` (2.3.1, date only). |
| login_menu | none | No upstream change. |
| navigation | none | No upstream change. |
| news | none | Replaced (unmarked): `e_event.php`, `news.php`, `plugin.xml`. |
| page | none | Already equal to upstream after the marker removal (#7028: `e_related.php`, `plugin.xml` 1.0.3). |
| pm | none | No upstream change. |
| rss_menu | none | `e_url.php` (#7022) already equal to upstream. `rss.php`: unchanged upstream, three markers untouched. |
| siteinfo | none | No upstream change. |
| tinymce4 | **STOP 7** | Replaced: `plugin.xml` (1.1.0, date `2026-12-07`). Merged: `wysiwyg_class.php` (engine dialects, `205b33da1`); it keeps two Lite comment lines that say `eplugins/tinymce4/admin_config.php` (Lite commit `3db9557cc`, unmarked, left as they are). `e_footer.php`, `engines/.gitattributes`, `engines/tinymce4/*` (86 files): equal to upstream. |
| user | none | No upstream change. |

**STOP 7 — `eplugins/tinymce4/engines/hugerte/`**: 45 upstream-only files (`hugerte.min.js`, `license.txt`, plugins,
skins, theme). `wysiwyg_class.php::engine()` (read, `:252–257`) returns the plugin pref `engine` when it is `tinymce4`
or `hugerte`, otherwise `tinymce4`. Nothing in the synced Lite code sets that pref, and `e_footer.php` loads
`engines/tinymce4` only (grep for `hugerte` in the PHP files of the plugin and in `js_manager.php`: the two arrays in
`wysiwyg_class.php` only). **Instruction: add all 45, byte-identical, no markers** — `f274c0bcd` (blob ids compared
with upstream for all 45).

### forum: dependencies (changes since the previous round only)

- `forum_stats.php` no longer creates `e107forum` for the rank call (`$rank->getRanks($row)`), and counts threads
  with `QueryBuilder::whereIn()` (`ehandlers/Database/QueryBuilder.php:855`, present).

### pm: dependencies (changes since the previous round only)

- None.

### chatbox_menu: dependencies (changes since the previous round only)

- New: `chat.php` calls `QueryBuilder::decrementNotBelowZero()` (`ehandlers/Database/QueryBuilder.php:2519`,
  present in Lite).

### Skipped (report only)

- `githubSyncLite` (Lite-only) — skipped by §7.
- Upstream-only plugins skipped by §7: `_blank`, `admin_menu`, `alt_auth`, `banner`, `blogcalendar_menu`,
  `comment_menu`, `contact`, `faqs`, `gallery`, `gsitemap`, `hero`, `import`, `linkwords`, `list_new`,
  `newforumposts_main`, `newsfeed`, `newsletter`, `online`, `poll`, `search_menu`, `signin`, `social`, `tagcloud`.
  Changed upstream in this range (not taken): `_blank`, `alt_auth`, `contact`, `faqs`, `gallery`, `gsitemap`,
  `import`, `poll`.

---

## Markers

Counted with `git grep` over the tracked `*.php`, `*.js`, `*.css` files (combined) and `*.xml` (separately), lines.

| Marker | before (php/js/css) | before (xml) | after (php/js/css) | after (xml) |
|---|---|---|---|---|
| `LITE MODIFICATION` | 186 | 5 | 47 | 1 |
| `LITE FEATURE` | 3 | 0 | 3 | 0 |
| `LITE-SKIP` | 86 | 0 | 86 | 0 |

`upstream PR #N (pending merge)` markers among the `LITE MODIFICATION` lines:

| PR | before (php/js/css) | before (xml) | after |
|---|---|---|---|
| #6895 | 1 | 0 | 1 (kept, still open) |
| #6973 | 2 | 2 | 0 |
| #6976 | 23 | 0 | 0 |
| #6983 | 12 | 1 | 0 |
| #6985 | 2 | 0 | 0 |
| #7007 | 6 | 0 | 0 |
| #7009 | 21 | 0 | 0 |
| #7016 | 10 | 0 | 0 |
| #7022 | 18 | 0 | 0 |
| #7028 | 3 | 1 | 0 |
| #7035 | 42 | 0 | 0 |
| **Total** | **140** | **4** | **1** |

- **Removed by instruction (§7.0):** 139 php/js/css + 4 xml, listed per PR above. 186 − 139 = 47; 5 − 4 = 1.
- Added: none. Removed otherwise: none. `LITE FEATURE`, `LITE-SKIP`: no difference.

## Checks

- `php -l` (PHP 8.3.6) on all added/modified PHP files of the branch (`git diff --name-only --diff-filter=AM
  main..HEAD -- '*.php'`): no errors. Done per directory before each commit as well.
- After the STOP resolutions: `ehandlers/` +8 −1, `elanguages/` +1, `eadmin/` +1, `eweb/` −1, `eplugins/` +45.
  The counts in the next line are from before the resolutions.
- `git diff --name-only main..HEAD`: `elanguages/` (9), `ehandlers/` (46), `eadmin/` (20), `eweb/` (4), root (5:
  `class2.php`, `fpw.php`, `index.php`, `signup.php`, `thumb.php`), `ecore/` (11), `ethemes/` (1:
  `bootstrap3/admin_theme.php`, marker line only), `eplugins/` (22) — plus `audit/`. The counts include the files
  where only a PR marker line was removed.
- `git status` clean, no `.rej` / `.orig`.
- Branch `sync-upstream-2026-12-08` pushed; no merge, no PR, nothing pushed to `main`.

---

## Contact (1:1 from upstream)

Added after round 6 on the same branch and the same baseline (`cc2d22cd3`). Commit `b2f935c00`
"sync(contact): take contact from upstream cc2d22cd3". HEAD before: `280739726`.

**Updated rule:** root `contact.php` and the plugin `contact` are synced from upstream from now on. `contact.php` is
removed from the "pending, do not add" list (§7.2) and `contact` from the skipped upstream-only plugins (§7.6); the
lists in sections 5 and 8 above describe the state before this change.

### Files added (Lite paths)

- `contact.php`
- `eplugins/contact/contact_menu.php`
- `eplugins/contact/e_url.php`
- `eplugins/contact/plugin.xml` (version `1.0.1`, `installRequired="false"`)

All four are blob-identical to upstream. No directory literal needed mapping: the files reach other code through
`e_HANDLER`, `e_HTTP`, `{e_BASE}` and `__DIR__`. No markers.

### Dependencies (checked, not changed)

| Used by contact | Path in Lite | Exists | Identical to upstream |
|---|---|---|---|
| core template `contact` (`layout`, `info`, `form`, `menu`, `email`) | `ecore/templates/contact_template.php` | yes | yes |
| shortcode batch (`recipientQuery()`, `withImagecode()`, `wrapper()`) | `ecore/shortcodes/batch/contact_shortcodes.php` | yes | yes |
| language file (`e107::lan('core','contact')`, `LAN_CONTACT_*`) | `elanguages/English/lan_contact.php` | yes | yes |
| `secure_image::FORM_CONTACT`, `invalidCode()` | `ehandlers/secure_img_handler.php` | yes | yes |
| `e_session::modeUsesToken()`, `check()`, `checkFormToken()` | `ehandlers/session_handler.php` | yes | yes |
| `sendemail()` (copy to the sender) | `ehandlers/mail.php` | yes | yes |
| `e107::coreTemplatePath()`, `canonical()`, `route()`, `redirect()`, `getEmail()` | `ehandlers/e107_class.php` | yes | marked file, differs only as described in section 2 |
| constant `SITECONTACTINFO` (pref `sitecontactinfo`) | `class2.php:697` | yes | yes (file differs by the two mapped defaults only) |
| prefs `contact_visibility`, `sitecontacts`, `contact_filter`, `contact_emailcopy`, `contact_info` | `ecore/xml/default_install.xml:51–55`, `:299` | yes | the same entries as upstream (`:50–54`, `:298`) |
| DB tables | none of its own; the recipient is read from `user` through `contact_shortcodes::recipientQuery()` | — | — |

No theme in Lite or upstream ships its own `contact_template.php`. Nothing missing, nothing different: no STOP.

### Install and routing (read in code)

1. **`ecore/xml/default_install.xml`:** Lite has both upstream entries — `'contact' => '1.0'` in `plug_installed`
   (`:255`, upstream `:254`) and the sitelink "Contact Us" → `contact.php` with `link_sefurl` `index`, `link_owner`
   `contact` (`:864–877`, upstream one line earlier). No STOP.
2. **Existing Lite site:** `contact.php` is a root script; it needs only the core files in the table, so it works
   without any plugin install step (`installRequired="false"`). For the SEF address `/contact`:
   `e_url::matchesFor()` (`ehandlers/application.php:242`) and `e107::url()` (`ehandlers/e107_class.php:4974`) both
   require a non-empty `e_url_list['contact']` pref, and `e107::getUrlConfig()` reads only the plugins in that list.
   `e_plugin::buildAddonPrefLists()` (`ehandlers/plugin_class.php:1246`) writes `e_url_list/<plugin>` for every
   installed plugin that has an `e_url.php`; it runs from Database » Scan plugin directories (`eadmin/db.php:2241`).
   So: run the scan once, then check that `contact` is switched on under URL Configuration (`eadmin/eurl.php`,
   `urlstatus`), with mod_rewrite active (`e_MOD_REWRITE`). Assumption, not read to the end: the scan first adds the
   new folder to the `plugin` table as installed (`plugin_class.php:1857`, `installRequired` false → installed).
   The simple e_url routes are read from the pref on every request; nothing in that path uses the URL profile
   cache, so Profiles » Update is not needed (assumption: no other cache holds the list).
   Until the plugin is registered, `e107::canonical('contact')` gets `false` from `e107::url()` and adds no canonical
   link; the page itself still works.
3. **Nothing to show:** `contact_front::init()` (`contact.php:35–38`) calls `e107::redirect()` (home) when the form
   is not offered, no sign-up notice applies and there are no contact details.
4. **Links to the contact page in Lite:** the sitelink in `ecore/xml/default_install.xml:866` and two in
   `ethemes/bootstrap5/install/install.xml:87`, `:151` (`contact.php`). They pointed to a missing file until now and
   are valid with this commit. No template or menu in Lite links to a contact page that is still missing.

### STOPs

None.

### Markers

| Marker | before (php/js/css) | before (xml) | after (php/js/css) | after (xml) |
|---|---|---|---|---|
| `LITE MODIFICATION` | 47 | 1 | 47 | 1 |
| `LITE FEATURE` | 3 | 0 | 3 | 0 |
| `LITE-SKIP` | 86 | 0 | 86 | 0 |

### Checks

`php -l` clean on the three PHP files. Commits of this task touch only `contact.php`, `eplugins/contact/` and this
report. `git status` clean, no `.rej` / `.orig`. Pushed; no merge, no PR, nothing to `main`.
