# Sync report (round 5) — e107-2.4.x-Lite ← e107inc/e107 master

## Baseline

| | |
|---|---|
| Lite `main` HEAD | `3db401690bae941edb2f6558c517e9d85af65a63` (2026-12-03T10:04:49+01:00, "Merge remote-tracking branch 'origin/sync-upstream-2026-10-26'"); tag `2.4.0.7` points at it |
| Upstream `master` (new baseline) | `917397200095fd477a4f2a0f30f622e659645c3f` (2026-11-29T01:08:23+11:00) |
| Previous baseline | `5f9c8f8d481c36d7b3c4cac3a6e4ca85707a5224` (2026-10-24T19:50:19+02:00) — report `audit/sync-upstream-report-2026-10-26-1813.md` |
| Branch | `sync-upstream-2026-12-03` (created from `main`) |
| Version note | Tag `2.4.0.7` exists. `eadmin/ver.php` set to `2.4.0.8 (git)` (§7.1). |

Rules: the same as in the previous four rounds; every earlier decision stays valid. Files were processed with a 3-way
merge (base = previous upstream `5f9c8f8d4`, ours = Lite, theirs = new upstream `917397200`). The previous baseline is
an ancestor of the new one. Every unmarked file changed upstream was byte-identical to the previous upstream version
(except `class2.php`: the two mapped directory defaults), so the merge equals "replace". No added line of the synced
code carries an `e107_*` directory literal (checked on every directory diff, `ehandlers/vendor/` excluded).

As in round 3, each STOP was left untouched (one-sided files not added, the colliding file or hunk not applied) and
everything else was processed and committed. The instructions came in a second step; each resolution is a separate
commit (see the STOP table).

Between `832cab8a7` and `bd4c0f658` the branch did not run: the synced code called classes that existed only in the
STOP 1 list (e.g. `e107::getLanguageFallback()` → `\e107\Language\Fallback` from `class2.php` on every request).
Resolved by STOP 1.

**Behaviour change in this round (STOP 3):** the front-end admin edit of another account is dropped, as upstream. The
profile edit button shown to an admin on another member's profile leads to `eadmin/users.php?mode=main&action=edit&id=<id>`;
`usersettings.php` edits only the signed-in user's own account.

### Commits

| Commit | Scope |
|---|---|
| `37f46d168` | sync(elanguages): align with upstream master 917397200 |
| `832cab8a7` | sync(ehandlers): align with upstream master 917397200 |
| `a68584e06` | sync(eadmin): align with upstream master 917397200 |
| `5998f88c5` | sync(eweb): align with upstream master 917397200 |
| `95c49572f` | sync(root): align with upstream master 917397200 |
| `c994fe41e` | sync(ecore): align with upstream master 917397200 |
| `bc635e256` | sync(eplugins/forum): align with upstream master 917397200 |
| `8ed9f42f7` | sync(eplugins/pm): align with upstream master 917397200 |
| `6d2e7b1fd` | sync(eplugins/rss_menu): align with upstream master 917397200 |
| `66e0a0406` | audit: report |
| `bd4c0f658` | sync(ehandlers): add 12 upstream-only files (STOP 1) |
| `1a1d7dfbc` | sync(eadmin): update_routines admin-skin block removed as upstream (STOP 2) |
| `9fc170c3e` | sync(ecore): profile edit link as upstream, two markers removed (STOP 3) |
| `b11c2a070` | sync(eplugins/rss_menu): rss.php upstream changes around markers (STOP 4) |
| (this commit) | audit: STOP resolutions |

### STOPs

| # | Where | What | Instruction / resolution |
|---|---|---|---|
| 1 | `ehandlers/` | 12 upstream-only files, new in this range (10 classes the synced code uses, 2 vendor text files) | add all 12 without changes — `bd4c0f658` |
| 2 | `eadmin/update_routines.php` | upstream removes the "force admin skin on every core update" block that the three `admin-exas-core.css` markers modify | option (b): take the upstream deletion, three markers removed — `1a1d7dfbc` |
| 3 | `ecore/url/user/url.php` | upstream edits the `profile/edit` line the marker replaces; upstream also removed the front-end admin edit from `usersettings.php` | align with upstream in `url/user/url.php` and `shortcodes/batch/user_shortcodes.php`, two markers removed, `override/url/usersettings/*` kept — `9fc170c3e` |
| 4 | `eplugins/rss_menu/rss.php` | upstream changes the `<link>` line next to the removed `88x31` lines of the channel-image marker (git conflict) | the proposal: new `<link>`, every other upstream hunk, `<width>` / `<height>` stay removed, markers unchanged — `b11c2a070` |

Details are in the directory sections.

### Upstream commit range `5f9c8f8d4..917397200` (185 commits)

<details><summary>185 commits (short SHA, commit date, subject)</summary>

| Commit | Date | Subject |
|---|---|---|
| `917397200` | 2026-11-29 | Merge pull request #7029 from e107inc/e107help/6692 |
| `a4f705e07` | 2026-11-28 | fix(page): size {CHAPTER_IMAGE} where the chapter template reaches it |
| `b069c10e4` | 2026-11-28 | Merge pull request #7005 from e107inc/e107help/6639 |
| `5d6efaddd` | 2026-11-28 | Merge pull request #7026 from e107inc/e107help/6894 |
| `fbf74a8fa` | 2026-11-28 | Merge pull request #7019 from e107inc/e107help/6915 |
| `d91d4795c` | 2026-11-28 | Merge pull request #7017 from e107inc/e107help/6913 |
| `29464e2ac` | 2026-11-28 | Merge pull request #7013 from e107inc/e107help/6853 |
| `e43044620` | 2026-11-28 | Merge pull request #7003 from e107inc/e107help/6595 |
| `ed2ee3b7f` | 2026-11-28 | Merge pull request #6993 from e107inc/e107help/6922 |
| `8d6e20995` | 2026-11-28 | Merge pull request #7001 from e107inc/e107help/6810 |
| `e287c2b44` | 2026-11-28 | Merge pull request #7011 from e107inc/e107help/6900 |
| `004237a5e` | 2026-11-28 | Merge pull request #7008 from e107inc/e107help/6877-maintenance-removal |
| `3260d0eea` | 2026-11-28 | Merge pull request #6998 from e107inc/e107help/6585 |
| `9015922ce` | 2026-11-28 | Merge pull request #6996 from e107inc/e107help/6619 |
| `0801840a9` | 2026-11-28 | Merge pull request #6991 from e107inc/e107help/6607 |
| `7dd4d6890` | 2026-11-28 | Merge pull request #6997 from e107inc/e107help/6557 |
| `7f3c17f43` | 2026-11-28 | Merge pull request #6986 from e107inc/e107help/6547 |
| `b67a4cc0b` | 2026-11-27 | fix(frontpage): take the web path off the front of a page only |
| `c5c5667e4` | 2026-11-27 | fix(router): retry a missed SEF address against its path alone |
| `e73926e58` | 2026-11-27 | fix(contact): send a visitor home when the contact page has nothing for them |
| `b1d4f36b7` | 2026-11-27 | fix(error): key error.php's boot flags so class2.php sees them |
| `8eb45701a` | 2026-11-27 | fix(parser): cleanHtml() unwraps a disallowed tag instead of deleting its text |
| `5a3910972` | 2026-11-27 | fix(parser): init() puts back the default attributes of every tag |
| `1f9ae07a6` | 2026-11-27 | fix(pm): remove the admin Maintenance page, which never ran |
| `e6517264a` | 2026-11-27 | fix(rss): declare the Atom namespace in the Atom feed |
| `bed4df749` | 2026-11-27 | fix(rss): name the site's primary address in every feed |
| `e3a52dc24` | 2026-11-27 | fix(prefs): a save that asks for no logs writes no admin log row |
| `34ab20380` | 2026-11-27 | fix(banner): label the client statistics with the banner plugin's own phrases |
| `7eb753c7b` | 2026-11-27 | fix(banner): caption the client pages with the plugin's name |
| `f39082fa9` | 2026-11-27 | fix(update): leave the chosen admin skin alone on each core update |
| `8305a2e05` | 2026-11-27 | fix(banlist): take the import lock for every ban-list import, not only a replace |
| `2649ab78c` | 2026-11-27 | test(admin-ui): prove which has-error marks reach the Save guard |
| `59b68caef` | 2026-11-27 | fix(ranks): rank a member passed to getRanks() as a row on PHP 8 |
| `274a337d9` | 2026-11-27 | fix(ranks): fill a special rank the rank table lacks from the built-in default |
| `283995039` | 2026-11-27 | fix(news): break generated summaries at blocks and non-breaking spaces |
| `ee80eb9be` | 2026-11-27 | fix(pref): stop getPlugConfig() including a plugin's e_pref/ override file |
| `784303bd1` | 2026-11-28 | Merge pull request #6987 from e107inc/e107help/users-edit-test-clears-its-query-string |
| `fce8586bd` | 2026-11-27 | test(users): take the admin editor's query string back out of the suite's environment |
| `3cd24355e` | 2026-11-27 | Merge pull request #6984 from e107inc/e107help/6004-followup |
| `c59a749c1` | 2026-11-27 | test(users): follow the admin edit path to the admin user editor |
| `dc3a183d4` | 2026-11-27 | Merge pull request #6981 from e107inc/e107help/6004 |
| `c1c3bac2f` | 2026-11-27 | refactor(usersettings): remove the front-end admin-edit path |
| `4d6acfa41` | 2026-11-27 | feat(users): give the admin edit form what the member's own form has |
| `fbbe3e430` | 2026-11-27 | Merge pull request #6978 from e107inc/e107help/6434 |
| `0696358cd` | 2026-11-27 | Merge pull request #6975 from e107inc/e107help/6752-recording-tests |
| `3b745159a` | 2026-11-27 | Merge pull request #6974 from e107inc/e107help/6531 |
| `226151b57` | 2026-11-27 | Merge pull request #6971 from e107inc/e107help/5728 |
| `08502374f` | 2026-11-27 | Merge pull request #6969 from e107inc/e107help/6580 |
| `e89353e92` | 2026-11-27 | Merge pull request #6967 from e107inc/e107help/6538 |
| `a4238aab6` | 2026-11-27 | Merge pull request #6963 from e107inc/e107help/6945 |
| `363db9e88` | 2026-11-27 | Merge pull request #6961 from e107inc/e107help/5687-pixels |
| `aa1370e2e` | 2026-11-27 | Merge pull request #6962 from e107inc/e107help/5996-admin-lan |
| `4d8cc20ef` | 2026-11-27 | Merge pull request #6952 from e107inc/e107help/6873 |
| `298bd42dc` | 2026-11-27 | Merge pull request #6959 from e107inc/e107help/6052 |
| `8feb6b62a` | 2026-11-27 | Merge pull request #6956 from e107inc/e107help/6028 |
| `913e3c36a` | 2026-11-27 | Merge pull request #6954 from e107inc/e107help/6909 |
| `0f245b510` | 2026-11-27 | Merge pull request #6948 from e107inc/e107help/6837 |
| `21a081676` | 2026-11-27 | Merge pull request #6946 from e107inc/e107help/6878 |
| `1a13d2666` | 2026-11-27 | fix(form): show the stored value read-only where a field's optArray is not an array |
| `b3cc6b980` | 2026-11-27 | fix(cpage): report a page delete when the page had no menu placement |
| `90657db50` | 2026-11-27 | test(index): record the status each unanswered address gets |
| `fe240998a` | 2026-11-27 | test(eFront): record the dispatch loop, its forwards and its failures |
| `25ad0ad35` | 2026-11-27 | test(eResponse): record the body, title, render mode, meta and send behaviour |
| `ccfe231c6` | 2026-11-27 | test(eRequest): record what the legacy request does today |
| `f866066a0` | 2026-11-27 | Merge pull request #6938 from e107inc/e107help/6879 |
| `3d10d8fbc` | 2026-11-27 | fix(db_verify): place a ticked missing column after one the table has |
| `4ce7cc27c` | 2026-11-27 | feat(db_verify): check user_extended against the fields its struct defines |
| `6045d6b7c` | 2026-11-28 | Merge remote-tracking branch 'origin/master' into e107help/6879 |
| `5067eb949` | 2026-11-27 | fix: act on a failed download where a caller used to read its error page |
| `ddca701f7` | 2026-11-27 | fix(file): fail a download that answers with an error or nothing |
| `4ec82e83e` | 2026-11-27 | Merge pull request #6950 from e107inc/e107help/6874 |
| `5a0510e05` | 2026-11-27 | fix(cpage): delete through the list delete trigger from the Overview list |
| `744aabfb2` | 2026-11-27 | fix(plugins): hold the core plugin list to the plugin folders |
| `a1c9257e9` | 2026-11-27 | fix(pages): pass {CPAGETHUMBNAIL}'s documented sizes to the thumbnail |
| `7b95dae41` | 2026-11-27 | feat(theme): load the theme's admin language file before its theme_config.php |
| `16dffc524` | 2026-11-27 | feat(privacy): remove the install and upgrade statistics images |
| `2182a5db3` | 2026-11-27 | test: share the parser for what an untouched form posts |
| `fc04154c8` | 2026-11-27 | fix(user): keep the member list's place when the page size or order changes |
| `33d295bbe` | 2026-11-27 | fix(newsletter): refuse to delete a newsletter that still has issues |
| `17deb603b` | 2026-11-27 | fix(url): carry a module's varTemplates down to its rules |
| `3d95ae1a1` | 2026-11-27 | Merge pull request #6936 from e107inc/e107help/6828 |
| `e1139b239` | 2026-11-27 | fix(newsfeed): fetch each feed once per update interval |
| `0ce096545` | 2026-11-27 | fix(newsletter): make the Delete buttons delete |
| `46279a297` | 2026-11-27 | fix(newsletter): keep every subscriber when the admin list meets a repeat |
| `89a396fd7` | 2026-11-27 | fix(newsletter): ask before subscribing from the legacy menu |
| `4cc2bb88d` | 2026-11-27 | fix(newsletter): keep the subscriber list when a member joins or leaves |
| `9097960ee` | 2026-11-27 | fix(import): put back the space before the Drupal 8 user query's WHERE |
| `0316d7967` | 2026-11-27 | fix(import): give an imported user's extended fields the new user's id |
| `f550011f9` | 2026-11-27 | fix(pages): aim the chapter change at the Additional tab as the form draws it |
| `ee2a4a203` | 2026-11-27 | fix(import): copy users when existing data is kept in three providers |
| `4ba50bdc2` | 2026-11-27 | fix(pages): read {CPAGETHUMBNAIL}'s alt text from its parameters |
| `3a16f7367` | 2026-11-27 | fix(php): declare the properties e107forum and list_admin assign |
| `2e6ad87bd` | 2026-11-27 | Merge pull request #6917 |
| `1cde7b83b` | 2026-11-27 | Merge pull request #6862 |
| `30f795875` | 2026-11-27 | Merge pull request #6911 |
| `df7d8cf89` | 2026-11-27 | fix(alt_auth): show the field copy and conversion help on the LDAP and other database pages |
| `857f24bfa` | 2026-11-27 | Merge pull request #6921 from tgtje/master |
| `a26e70da5` | 2026-11-28 | chore: `e107_languages/English/lan_installer.php`: Consistent spacing |
| `93a17410c` | 2026-11-27 | Merge pull request #6930 |
| `f8e559374` | 2026-11-27 | Merge pull request #6925 |
| `29715d9e8` | 2026-11-27 | Merge pull request #6926 |
| `3be67c831` | 2026-11-27 | Merge pull request #6923 |
| `debfdb035` | 2026-11-26 | Merge pull request #6934 from e107inc/e107help/6933 |
| `6ce356f7c` | 2026-11-25 | fix(iphandler): carry on in ban() when the host name has no dot |
| `61f32673c` | 2026-11-22 | test(harness): refuse the worktree's own site while a run lasts |
| `0508e19c5` | 2026-11-22 | test(harness): answer every name lookup at the network boundary |
| `0e2192af9` | 2026-11-23 | Merge pull request #6928 from e107inc/e107help/tests-stay-inside-their-sandbox |
| `806149285` | 2026-11-22 | test(harness): say why the entrypoint opens the docroot to Apache |
| `0a012da26` | 2026-11-22 | test(harness): look up only names a test has declared |
| `80af84187` | 2026-11-22 | test(harness): put back the e107.htaccess an install renames |
| `a8b8db9a1` | 2026-11-22 | test(xup): look up the failed OpenID identifier on the sandbox's own site |
| `c033e6a01` | 2026-11-22 | test(file): serve the redirect fixture from PHP's own server alone |
| `9feb2c7ac` | 2026-11-22 | chore(deps): move phpmailer/phpmailer to ^7.0, downgraded |
| `c139a77f0` | 2026-11-22 | chore(deps): refresh the root lock within its constraints, downgraded |
| `fec39f95f` | 2026-11-22 | refactor: give each catch the downgrade doubles a single call |
| `d8c531495` | 2026-11-22 | docs(rector): describe the substr casts and the runner as they stand |
| `3c6c3b50a` | 2026-11-22 | fix(rector): spell is_a() of a literal class name as instanceof |
| `8ccf87020` | 2026-11-22 | fix(rector): name null for a skipped new-in-initializer parameter |
| `c0b392714` | 2026-11-22 | fix(rector): print an anonymous class's constructor arguments |
| `6facc67a8` | 2026-11-22 | fix(sitelinks): sort the admin navigation with eShims::strcoll() |
| `384743695` | 2026-11-22 | feat(shims): add eShims::strcoll(), for PHP 8.6's deprecation of strcoll() |
| `637d9efa2` | 2026-11-22 | ci: test on PHP 8.6 |
| `64ac37ec2` | 2026-11-19 | test(e107): invoke encodeRequestUrl() without an object |
| `c1f359dff` | 2026-11-19 | test(cache): hand the cache hammer an absolute handler path |
| `dd8ced6f8` | 2026-11-19 | fix(session): give core's save handlers the two methods PHP 8.6 expects |
| `b4f637ef1` | 2026-11-19 | feat(shims): add eShims::session_create_id() for PHP 5.6 and 7.0 |
| `4480e8475` | 2026-11-15 | Missing LAN (only master) |
| `7391ca0ef` | 2026-11-15 | Merge pull request #6920 from e107inc/e107help/6918 |
| `cf08619c2` | 2026-11-15 | fix(admin): move the Menu Manager highlight to the layout being edited |
| `3b4fd62a7` | 2026-11-10 | docs(credits): stop crediting MagpieRSS |
| `c66a228af` | 2026-11-10 | feat(magpie_rss): normalise feeds that name no version |
| `f2748ac6e` | 2026-11-10 | fix(magpie_rss): replace MagpieRSS with a clean-room rewrite |
| `d8a313bb5` | 2026-11-10 | test(support): share the processor-time helpers as a trait |
| `1d2face06` | 2026-11-08 | Merge pull request #6907 from e107inc/e107help/event-callbacks-run-on-an-instance-below-php-8 |
| `f4ef908f9` | 2026-11-08 | test(social): read the description copies through HtmlAttributes |
| `d21d2ce46` | 2026-11-08 | fix(event): call an event callback statically only when it is declared static |
| `f93ea65a9` | 2026-11-08 | Merge pull request #6902 from e107inc/e107help/backups-leave-no-persistent-connection |
| `de7b5f8ef` | 2026-11-08 | Merge pull request #6904 from e107inc/e107help/public-thumbnails-need-no-connection |
| `22f0357e2` | 2026-11-07 | fix(thumb): look restricted media up in a cached index, not per image |
| `8ae5b9731` | 2026-11-07 | fix(db): stop a backup leaving a persistent connection in the worker |
| `19a56508f` | 2026-11-07 | Merge pull request #6901 from e107inc/e107help/expression-builder-find-any-in-set |
| `adf10b813` | 2026-11-07 | feat(db): match any of several entries in a comma-separated column |
| `3c361ac78` | 2026-11-07 | Merge pull request #6887 from scottdd/fix/error-page-null-response |
| `540798a8a` | 2026-11-07 | refactor(error_page): drop the comment on the response guard |
| `0a4278d88` | 2026-11-07 | test(error_page): build eUrl before swapping the front response |
| `495790033` | 2026-11-07 | Merge pull request #6882 from e107inc/e107help/6876 |
| `8c44798f2` | 2026-11-07 | Merge pull request #6881 from e107inc/e107help/6875 |
| `5d4b61484` | 2026-11-07 | Merge pull request #6885 from e107inc/e107help/6877 |
| `376ea5824` | 2026-11-07 | Merge pull request #6888 from scottdd/fix/iphandler-banretrigger-readable |
| `6a44b29d6` | 2026-11-07 | Merge pull request #6892 from e107inc/e107help/e-url-strips-only-the-leading-base-path |
| `dddec7a1d` | 2026-11-07 | Merge pull request #6896 from e107inc/e107help/harness-base-path-routes-sef |
| `5f06c5fa3` | 2026-11-07 | fix(harness): route SEF addresses on a site served from a subdirectory |
| `4c4ab4d73` | 2026-11-06 | fix(e_url): take the web path off the front of the request only |
| `ad6b58f3f` | 2026-11-04 | fix(file): refuse a host that ends in a number before either resolver is asked |
| `5806dc2a0` | 2026-11-04 | fix(iphandler): skip banRetriggerAction() when nothing is queued |
| `cf4248bf1` | 2026-11-02 | fix(error_page): guard null eFront::getResponse() on standalone error.php |
| `36e34a88c` | 2026-11-01 | fix(pm): apply the outbox limits as the Limits page stores them |
| `4041e4948` | 2026-11-01 | fix(pm): store the limit mode the Limits page's Update sets |
| `2456a4cde` | 2026-11-01 | fix(alt_auth): read the LDAP settings as name and value |
| `9d0c1ef96` | 2026-10-31 | fix(theme): set an uploaded theme as the site theme it was uploaded as |
| `f0dc448d6` | 2026-10-30 | Merge pull request #6869 from e107inc/e107help/jslib-etag-from-content |
| `cc6b2bfd8` | 2026-10-30 | Merge pull request #6868 from e107inc/e107help/contact-form-posted-arrays |
| `67b58bc60` | 2026-10-30 | fix(contact): read a contact field posted as a list as one left blank |
| `fa526d861` | 2026-10-30 | fix(jslib): give the combined scripts an ETag of their own content |
| `39cee2fd4` | 2026-10-30 | Merge pull request #6866 from scottdd/fix/magpie-rss-xmlparser |
| `ca28a7f16` | 2026-10-30 | fix(magpie_rss): accept XMLParser instance from xml_parser_create() on PHP 8+ |
| `78a8ce2da` | 2026-10-29 | fix(language): let loadLanFiles() fill a plugin or theme file the language lacks |
| `620c1a7ca` | 2026-10-29 | fix(language): keep a pack file that stops with an error from taking the page down |
| `6394613e8` | 2026-10-29 | fix(language): define each phrase a language pack lacks, honouring noLanguageSubs |
| `2899128c7` | 2026-10-29 | feat(language): read a language file's phrases without running it |
| `3b693a86d` | 2026-10-29 | refactor(cache): keep the legacy LAN scan in a cache that stats before it hashes |
| `997185016` | 2026-10-29 | refactor(source): lift the literal reader out of the theme layout parser |
| `1986c03fe` | 2026-10-29 | Merge pull request #6855 from e107inc/e107help/6852 |
| `4f76293f5` | 2026-10-29 | Merge pull request #6859 from scottdd/fix/thumb-admin-strpos |
| `363984883` | 2026-10-28 | Merge pull request #6857 from e107inc/e107help/footer-cpu-load-divides-by-the-clock |
| `1ad3646f8` | 2026-10-28 | fix(thumb): close strpos() before != false in ADMIN constant check |
| `a18b9a555` | 2026-10-28 | fix(footer): work out the CPU load from the clock time, not its rounding |
| `719674a3c` | 2026-10-28 | fix(e_url): read a route target with no query string as an empty query |
| `1e845596b` | 2026-10-28 | Merge pull request #6847 from e107inc/e107help/6838 |
| `0d89596cf` | 2026-10-28 | Merge pull request #6850 from e107inc/e107help/void-element-test-builds-its-dom |
| `ff34ebd74` | 2026-10-28 | test(parser): build the old-libxml void element shape without parsing it |
| `e13ed3e2d` | 2026-10-28 | fix(links): drop only the sc_ prefix from a theme link function's label |
| `4f254c15c` | 2026-10-28 | fix(links): list no theme link functions when the theme's class is missing |
| `3fd546edb` | 2026-10-27 | Merge pull request #6839 from e107inc/e107help/6836 |
| `d4d124756` | 2026-10-26 | fix(shortcode): skip a plugin batch whose class is missing |

</details>

---

## 1. elanguages/ (← e107_languages/)

- One-sided files: none.
- **Replaced (unmarked), 4 files:** `English/admin/lan_banlist.php` (`BANLAN_IMPORT_REPLACE_BUSY` /
  `BANLAN_IMPORT_REPLACE_LOCK_FAILED` replaced by `BANLAN_IMPORT_BUSY` / `BANLAN_IMPORT_LOCK_FAILED`),
  `English/admin/lan_db_verify.php` (`DBVLAN_EXTENDED_FIELD_REFUSED`), `English/admin/lan_language.php` (`LANG_LAN_27`
  wording), `English/lan_installer.php` (`LANINS_151`, spacing).
- Merged around markers: none. Skipped no-target changes: none.

## 2. ehandlers/ (← e107_handlers/)

- **One-sided files — STOP 1 (new, not decided in §7).** Upstream-only, all added upstream in this range; nothing
  Lite-only (the six `search/*` files stay deleted, §7.3; not in upstream either).

  | File | Used by (Lite, after this sync) |
  |---|---|
  | `Cache/SourceDerived.php` | `ehandlers/e107_class.php` |
  | `Language/Fallback.php` | `ehandlers/e107_class.php` (`e107::getLanguageFallback()`, `:4217`), called from `class2.php` (every request with language files) and `ehandlers/message_handler.php` (guarded by `class_exists`) |
  | `Language/PhraseFile.php` | `ehandlers/e107_class.php` |
  | `Media/RestrictedMedia.php` | `ehandlers/e_thumbnail_class.php` |
  | `Pages/ChapterImage.php` | root `page.php:451`, `:637` (`CHAPTER_IMAGE`) |
  | `SessionHandlers/CreateSidTrait.php` | `ehandlers/SessionHandlers/DatabaseSessionHandler.php`, `NonblockingFilesSessionHandler.php` |
  | `Shims/Internal/SessionCreateIdTrait.php` | `ehandlers/Shims/InternalShimsTrait.php` |
  | `Shims/Internal/StrcollTrait.php` | `ehandlers/Shims/InternalShimsTrait.php:23` (`use Internal\StrcollTrait;`), which gives `eShims::strcoll()`. Verified by reading: the only caller in Lite is `ehandlers/sitelinks_class.php:1433`, inside `admin()` (`:1399`) — the sort callback of the admin navigation when `$sortlist` is true. No other file calls `strcoll()` (PHP files outside `vendor/`). |
  | `Shortcode/DeferredValue.php` | `ehandlers/shortcode_handler.php` |
  | `Source/LiteralReader.php` | `ehandlers/theme_layout_parser.php` |
  | `vendor/firebase/php-jwt/VERSION` | text file (`7.2.2`); no reference found in the package code (grep only) |
  | `vendor/phpseclib/phpseclib/VERSIONING.md` | documentation; not called |

  Without the ten classes the synced code ends in fatal errors (see the note in the Baseline section).

  **Instruction: add all 12 without changes** — added in `bd4c0f658`, byte-identical to upstream (no `e107_*`
  directory literal in them); `php -l` clean on the ten PHP files.
- **Replaced (unmarked), 26 files:** `Database/ExpressionBuilder.php`, `SessionHandlers/DatabaseSessionHandler.php`,
  `SessionHandlers/NonblockingFilesSessionHandler.php`, `Shims/InternalShimsTrait.php`, `admin_ui.php`,
  `application.php`, `db_debug_class.php`, `db_verify_class.php`, `e_db_pdo_class.php`, `e_parse_class.php`,
  `e_ranks_class.php`, `e_thumbnail_class.php`, `error_page_class.php`, `event_class.php`, `file_class.php`,
  `form_handler.php`, `iphandler_class.php`, `jslib_handler.php`, `login.php`, `magpie_rss.php`, `plugin_class.php`,
  `pref_class.php`, `shortcode_handler.php`, `sitelinks_class.php`, `theme_handler.php`, `theme_layout_parser.php`.
- **Replaced (unmarked), `vendor/`, 57 files:** `composer/installed.json`, `composer/installed.php`, `firebase/php-jwt`
  (6), `guzzlehttp/psr7` (5), `hybridauth/hybridauth` (1), `intervention/image` (4), `matthiasmullie/minify` (2),
  `paragonie/constant_time_encoding` (4), `phpmailer/phpmailer` (16, now 7.x), `phpseclib/phpseclib` (16),
  `symfony/polyfill-php80` (1). All were identical to the previous upstream version.
- **Merged around markers:**
  - `e107_class.php` — 16 upstream hunks (language fallback, `primarySiteUrl()`, `getLanguageFallback()`, …), none in
    `overridableDirs()` / `defaultDirs()` or in `coreUpdateAvailable()`; clean 3-way merge. The file differs from
    upstream only by the mapped directory arrays, the two marker lines ("no phone-home", now `:7068–7069`) and the
    indentation of the two lines after them (as before).
  - `message_handler.php` — `show_emessage()`: `global $tp, $pref`, the `lan_error.php` include wrapped in `try` /
    `catch(\Error)` with the language fallback. The two marked lines (`:1098`, `:1126`) and the mapped literals are
    untouched; clean merge.
- Skipped no-target changes: none.

## 3. eadmin/ (← e107_admin/)

- **One-sided files (decided in §7):** upstream-only `includes/{categories,classis,combo,compact,tabbed}.php` not added;
  Lite-only `includes/dashboard.php` kept (not synced).
- **Replaced (unmarked), 6 files:** `cpage.php`, `footer.php`, `frontpage.php`, `image.php`, `links.php`, `users.php`
  (the admin user editor now carries the fields of the member's own form, `4d6acfa41`).
- **Merged around markers:**
  - `admin.php` — `checkSiteUrl()` now compares `e107::primarySiteUrl()` with the `siteurl` pref. The `dashboard`
    whitelist marker (`:63–68`) is untouched (revert condition not met: upstream still allows only `infopanel` /
    `flexpanel`).
  - `update_routines.php` — taken: `theme_foot()` removed (`16dffc524` "remove the install and upgrade statistics
    images"; it printed a 1px image from `https://e107.org/e-install/…` after a core update). Its only callers
    (`eadmin/footer.php:292`, `ecore/templates/footer_default.php:291`) test `function_exists('theme_foot')`.
    **STOP 2** for the other hunk, see below.
- **§7.1:** `ver.php` — `$e107info['e107_version'] = "2.4.0.8 (git)";` (was `2.4.0.7 (git)`), marker kept, nothing else
  taken (upstream did not change the file).
- Skipped no-target changes: none.

**STOP 2 — `eadmin/update_routines.php`** (upstream `f39082fa9` "fix(update): leave the chosen admin skin alone on
each core update"). Upstream removes the whole block; Lite's three markers sit on three lines of that block.

Upstream removes (`update_core_database()`):
```php
		if(!$just_check)
		{
			if(e107::getConfig()->get('admincss') !== 'css/modern-dark-2.css')
			{
				e107::getConfig()->set('admincss','css/modern-dark-2.css')->save(false,true,false);
				e107::getMessage()->addSuccess("Admin skin has been updated to Modern Dark 2");
			}

		}
```
Lite (kept, `update_routines.php:662–670`):
```php
		if(!$just_check)
		{
			if(e107::getConfig()->get('admincss') !== 'css/admin-exas-core.css')  //LITE MODIFICATION
			{
				e107::getConfig()->set('admincss', 'css/admin-exas-core.css')->save(false,true,false); //LITE MODIFICATION
				e107::getMessage()->addSuccess("Admin skin has been updated to Backend Lite Mode"); //LITE MODIFICATION
		}

		}
```
Options: (a) keep the Lite block (every core update resets the admin skin to `admin-exas-core.css`, as today);
(b) take upstream — remove the block and its three markers (`LITE MODIFICATION` 54 → 51). Context: `eadmin/auth.php:30`
already forces the Lite admin theme on every admin request.

**Instruction: option (b)** — `1a1d7dfbc`: the whole block removed as upstream, with its three `//LITE MODIFICATION`
lines (**removed by instruction**). `eadmin/update_routines.php` is now byte-identical to upstream; `php -l` clean.
Confirmed after the change: `eadmin/auth.php:30` still carries
`// LITE MODIFICATION: force Lite admin theme (backend/dashboard/admin-exas-core.css)` and the file is unchanged
against `main`.

## 4. eweb/ (← e107_web/)

- One-sided files: none (`js/chap_script.js` stays deleted, §7.3; not in upstream either). Marked files: none.
- **Replaced (unmarked), 1 file:** `js/core/admin.jquery.js`.

## 5. Root

- **One-sided files:** all decided in §7 — upstream-only `.editorconfig`, `banner.php`, `composer.json`, `composer.lock`,
  `contact.php`, `download.php`, `email.php`, `gsitemap.php`, `online.php`, `print.php`, `request.php`, `search.php`,
  `submitnews.php`, `top.php`, `unsubscribe.php`, `upload.php` not added (changed upstream in this range, not taken:
  `composer.json`, `composer.lock`, `contact.php`); Lite-only `README.sk.md`, `README_links.md`, `REGISTRY-RULES.md`
  kept. `README.md`, `.gitignore`, `e107.robots.txt` kept as in Lite (unchanged upstream). `LICENSE`: unchanged
  upstream. `.gitmodules`: in neither tree.
- **Replaced (unmarked), 4 files:** `credits.php`, `error.php`, `user.php`, `usersettings.php`.
  `usersettings.php` (`c1c3bac2f` "remove the front-end admin-edit path"): an admin with permission `4` who opens
  `usersettings.php?<id>` is redirected to `eadmin/users.php?mode=main&action=edit&id=<id>`; any other query except
  `update` / `del=…` goes to the member's own form. The page edits only the signed-in member. See STOP 3.
- **Merged (unmarked, directory mapping only):** `class2.php` — the core language include announces the custom language
  files to `e107::getLanguageFallback()` (needs STOP 1). The two mapped defaults (`ehandlers/`, `eplugins/`, `:163`,
  `:168`) kept; no other difference to upstream.
- **Merged around markers:**
  - `page.php` — `CHAPTER_IMAGE` is now `new \e107\Pages\ChapterImage(…)` in two places (`:451`, `:637`; needs STOP 1).
    The 404 marker block (`:735…`) untouched.
  - `thumb.php` — the `ADMIN` detection bracket fix (`:175`). The marked `$HANDLERS_DIRECTORY` line (`:138`) untouched.
- `userposts.php`: unchanged upstream.
- **§7.2 — `install.php`:** Lite version kept, nothing taken. Upstream changes since the previous baseline (not taken):
  - `6394613e8` fix(language): define each phrase a language pack lacks — `include_lan()` ends with
    `e107::getLanguageFallback()->fill($path, false, is_array($result))` when `e_HANDLER` is defined.
  - `16dffc524` feat(privacy): remove the install and upgrade statistics images — both `$this->stats()` calls in
    `stage_8` and the `stats()` method removed. In Lite the two calls are already commented out under markers
    (`:2019`, `:2054`); the unused `stats()` method (`:2084`) is still in the file.

## 6. ecore/ (← e107_core/)

- **One-sided files decided in §7:** Lite-only `override/url/news/sef_url.php`,
  `override/url/usersettings/{index.html,sef_url.php,url.php}`, `templates/bootstrap5/{login,membersonly,signup,user}_template.php`
  kept; upstream-only `templates/bootstrap4/user_template.php` not ported; `shortcodes/batch/submitnews_shortcodes.php`,
  `templates/submitnews_template.php`, `shortcodes/single/{news_categories,news_category,newsfile,newsimage}.sc`,
  `templates/legacy/*` (5 files) pending, not added. `override/controllers/news/sef_url.php` not re-added. No other
  one-sided file.
- **Replaced (unmarked), 4 files:** `shortcodes/batch/news_shortcodes.php`, `shortcodes/batch/page_shortcodes.php`,
  `templates/footer_default.php`, `url/user/rewrite_url.php` (two commented `profile/edit` rules removed, doc comment).
- **Merged around markers:** `shortcodes/batch/admin_shortcodes.php` — one upstream hunk: the help file include is
  wrapped in `try` / `catch(\Error)` (`:267…`). The three markers (`:692`, `:1991`, `:2295`) untouched;
  `if(false /* getperms('0') */)` now at `:2296`.
- **Marked, no upstream change:** `templates/admin_icons_template.php`, `xml/default_install.xml` and the others listed
  in round 3. `dispatch.php`, `routes.php`, `templates/logout_template.php`: unchanged upstream.
- Skipped no-target changes: none.

**STOP 3 — `ecore/url/user/url.php`** (upstream `c1c3bac2f` "refactor(usersettings): remove the front-end
admin-edit path").

Upstream hunk (`case 'edit'` of `profile/*`, plus the doc comment
`profile/edit?id=xxx -> e107_admin/users.php?mode=main&action=edit&id=xxx`):
```php
-					//$url = e_ADMIN_ABS."user.php?mode=main&action=edit&id=".$params['id'];// 'usersettings.php?'.$params['id'];
-					$url = e_ADMIN."users.php?mode=main&action=edit&id=".$params['id'];// 'usersettings.php?'.$params['id'];
+					$url = e_ADMIN."users.php?mode=main&action=edit&id=".$params['id'];
```
Lite (before the resolution, `url.php:76–79`):
```php
					//$url = e_ADMIN_ABS."user.php?mode=main&action=edit&id=".$params['id'];// 'usersettings.php?'.$params['id'];
					//$url = e_ADMIN."users.php?mode=main&action=edit&id=".$params['id'];// 'usersettings.php?'.$params['id'];
					// LITE MODIFICATION: usersettings.php?ID link format
					$url = 	'usersettings.php?' . $params['id'];
```
The upstream change itself is only a comment clean-up on the line the marker replaces. What matters is the other half of
the same upstream commit: the synced `usersettings.php` (unmarked, replaced by §4) no longer edits another member.
Effect on Lite, read in the code (`usersettings.php:36–46`), not run:
- the marked link `usersettings.php?<id>` now redirects an admin with permission `4` to the admin user editor — the
  same target upstream links to directly;
- the Lite-only override route `usersettings/edit/user` (`ecore/override/url/usersettings/url.php:83`) builds
  `usersettings.php?id=<id>`; that query is not numeric, so the page sends the admin to their own settings form.

Options: (a) keep the marker as it is (works through the redirect); (b) take upstream's line and remove the marker
(`LITE MODIFICATION` −1); in both cases the Lite-only `override/url/usersettings/*` route for editing another user has
no working target any more and needs its own decision.

**Instruction: align with upstream** — `9fc170c3e`, `php -l` clean on both files:
- `ecore/url/user/url.php` — the upstream `profile/edit` line and doc comment taken, the marker
  `// LITE MODIFICATION: usersettings.php?ID link format` removed (**removed by instruction**). The file is now
  byte-identical to upstream.
- `ecore/shortcodes/batch/user_shortcodes.php` — `sc_user_settings_url()` (whole method read in Lite and upstream;
  upstream has the same method) taken from upstream; the marker `// LITE MODIFICATION: frontend admin-edit of another
  account.` (was `:573`, with its ten comment lines) removed (**removed by instruction**). Before: an admin
  (`getperms('0')`, or `getperms('4')` for a non-admin target) got `e107::getUrl()->create('usersettings/edit/user', …)`.
  Now, as upstream: `else if(ADMIN && getperms("4") && !$this->var['user_admin'])` →
  `e_ADMIN_ABS."users.php?mode=main&action=edit&id=".$this->var['user_id']`. Note the permission test is upstream's too:
  the button is no longer offered when the viewed account is an admin. The file is now byte-identical to upstream.
- `ecore/override/url/usersettings/{index.html,sef_url.php,url.php}` — kept unchanged.
- **Remaining callers of `usersettings/edit/user`:** none. Searched for `usersettings/edit` and `'usersettings'` in the
  whole tree outside `audit/`; the only hits are the two override configs themselves (doc comments, `create()` in
  `url.php:78–86`, the rule `'<id:[\d]+>' => array('edit/user', 'legacyQuery' => 'id={id}')` in `sef_url.php`) and the
  shortcode wrapper id `usersettings/edit` in `usersettings.php:125` (not a route). **The `edit/user` route is now
  unused**; not changed. If its SEF form `/usersettings/<id>` is requested, `e_QUERY` is `id=<id>` (not numeric), so
  `usersettings.php:44–48` redirects to the own form (read, not run). No `create('usersettings/edit/self')` caller was
  found either; that route is reached only as an incoming address (`/usersettings/`, `/usersettings/update`) when the
  override profile is selected.
- **Behaviour change:** the profile edit button for admins leads to `eadmin/users.php`; `usersettings.php` only edits
  the logged-in user's own account. `usersettings.php?<id>` opened by an admin with permission `4` redirects to the
  admin user editor (`usersettings.php:38–42`).
- The admin descriptions in the two override configs still say "frontend admin edit of another account"
  (`sef_url.php:85`, `url.php` `admin()`); left as they are.

## 7. ethemes/ (← e107_themes/)

- `_blank`, `voux`: skipped (§7.5). `backend` (Lite-only): not synced. `ethemes/index.html`: kept.
- `bootstrap3`, `bootstrap5`: no upstream change in this range (`e107_themes/` is unchanged as a whole). File lists
  identical to upstream; the only content differences are the two mapped `href=&quot;eadmin/admin.php&quot;` lines in
  `bootstrap3/install/install.xml` and `bootstrap5/install/install.xml` (as before). **Changed:** none.
  **Deleted:** none. **Added:** none. No commit.
- §7.7 Lite-only fixes checked in `main` before the run, all as described: `eadmin/auth.php:30` forces the Lite admin
  theme (marker); `ethemes/backend/theme_shortcodes.php:274–276` logout link carries `e-token` (marker);
  `ecore/shortcodes/batch/admin_shortcodes.php:2286` external links behind `if(false /* getperms('0') */)`;
  `eadmin/includes/infopanel.php` feeds (`:103–122`) and `renderFeedTabs()` (`:205–218`) under `//LITE-SKIP`;
  `eplugins/rss_menu/rss.php:532`, `:574`, `:722` markers; `eadmin/includes/dashboard.php`,
  `ethemes/backend/templates/dashboard_template.php`, `ethemes/backend/admin_style.css` present with `a00e26b`,
  `2bd745a`, `d393bcd` in their history. Of these files only `admin_shortcodes.php` was touched in this round (see §6).

## 8. eplugins/ (← e107_plugins/)

### Plugins in both Lite and upstream

| Plugin | One-sided files | Result |
|---|---|---|
| chatbox_menu | none | No upstream change. |
| download | none | No upstream change. |
| featurebox | none | No upstream change. |
| forum | none | Replaced (unmarked): `forum_class.php` (declares `public $e107;`, PHP 8.2 dynamic property), `plugin.xml` (2.3.1). Commit `bc635e256`. |
| login_menu | none | No upstream change. |
| navigation | none | No upstream change. |
| news | none | No upstream change. |
| page | none | No upstream change. |
| pm | none | Replaced (unmarked): `admin_config.php` (the Maintenance page removed, `1f9ae07a6`), `languages/English_admin.php` (its 18 phrases removed), `plugin.xml` (3.3), `pm.php`, `pm_func.php` (outbox limits). Commit `8ed9f42f7`. |
| rss_menu | none | Replaced (unmarked): `plugin.xml` (1.4.2), commit `6d2e7b1fd`. Merged around markers: `rss.php` (**STOP 4**, `b11c2a070`). |
| siteinfo | none | No upstream change. |
| tinymce4 | none | No upstream change. |
| user | none | No upstream change. |

**STOP 4 — `eplugins/rss_menu/rss.php`** (upstream `bed4df749` "name the site's primary address in every feed",
`e6517264a` "declare the Atom namespace in the Atom feed"). Upstream: new `$siteAddress = e107::primarySiteUrl();` in
`buildRss()`, eight `$pref['siteurl']` → `$siteAddress` replacements (RSS 0.92, RSS 2.0, RDF, Atom `<id>`), and
`xmlns='https://www.w3.org/2005/Atom'` → `http://…`. Seven of the nine hunks merge cleanly and touch no marker. One
conflicts, in the RSS 2.0 `<image>` block of the first marker (`:532`, "channel image resized to 500px wide, no
hardcoded 88x31"):

Upstream:
```php
 					<url>" . $imgPath . "</url>
-					<link>".$pref['siteurl']."</link>
+					<link>".$siteAddress."</link>
 					<width>88</width>
 					<height>31</height>
```
Lite (before the resolution, `rss.php:537–539`):
```php
					<url>" . $imgPath . "</url>
					<link>".$pref['siteurl']."</link>
					<description>".$tp->toRss($pref['sitedescription'])."</description>
```
Proposal: the marker's subject is the image size and the removed `<width>` / `<height>`; the `<link>` was kept as
upstream by the round 3 instruction. So: take `<link>".$siteAddress."</link>`, keep `<width>` / `<height>` removed, apply
the other hunks; all three markers stay.

**Instruction: the proposal** — `b11c2a070`, `php -l` clean. `<link>".$siteAddress."</link>` taken in the `<image>`
block, `<width>` / `<height>` stay removed, every other upstream hunk applied (`$siteAddress`, the Atom namespace).
The three markers are unchanged (now `:533`, `:575`, `:723`). The file differs from upstream only in the three marked
places (image `thumbUrl` 500px without `<width>` / `<height>`, `<category>` without `domain`, Atom `<logo>` 500px).

### forum: dependencies (changes since the previous round only)

- None (`forum_class.php` only declares the `$e107` property).

### pm: dependencies (changes since the previous round only)

- None new. Removed with the admin Maintenance page: 18 phrases `ADLAN_PM_59`, `_60`, `_62`–`_75`, `_78`, `_79`
  from `languages/English_admin.php`. Verified: none of the 18 names occurs anywhere in the tree any more (each
  searched as a whole word outside `audit/`). `ADLAN_PM_` appears only in `eplugins/pm/admin_config.php` and
  `eplugins/pm/languages/English_admin.php`, always as a full constant name — no name is built from a prefix
  (`constant('ADLAN_PM_'.…)` or similar), so there is no dynamic use.

### chatbox_menu: dependencies (changes since the previous round only)

- None.

### Skipped (report only)

- `githubSyncLite` (Lite-only) — skipped by §7.
- Upstream-only plugins skipped by §7: `_blank`, `admin_menu`, `alt_auth`, `banner`, `blogcalendar_menu`, `comment_menu`,
  `contact`, `faqs`, `gallery`, `gsitemap`, `hero`, `import`, `linkwords`, `list_new`, `newforumposts_main`, `newsfeed`,
  `newsletter`, `online`, `poll`, `search_menu`, `signin`, `social`, `tagcloud`. Changed upstream in this range (not
  taken): `alt_auth`, `banner`, `import`, `list_new`, `newsfeed`, `newsletter`.

---

## Markers

Counted with `git grep` over the tracked `*.php`, `*.js`, `*.css` files (combined) and `*.xml` (separately), lines.

| Marker | before (php/js/css) | before (xml) | after (php/js/css) | after (xml) |
|---|---|---|---|---|
| `LITE MODIFICATION` | 54 | 1 | 49 | 1 |
| `LITE FEATURE` | 3 | 0 | 3 | 0 |
| `LITE-SKIP` | 86 | 0 | 86 | 0 |

- **Removed by instruction (STOP 2)** — 3 php: `eadmin/update_routines.php:664`, `:666`, `:667`
  (`admin-exas-core.css` admin skin block).
- **Removed by instruction (STOP 3)** — 2 php: `ecore/url/user/url.php:78` ("usersettings.php?ID link format"),
  `ecore/shortcodes/batch/user_shortcodes.php:573` ("frontend admin-edit of another account").
- 54 − 3 − 2 = 49. Added: none. `LITE FEATURE`, `LITE-SKIP` and xml: no difference.

## Checks

- `php -l` (PHP 8.3.6) on all added/modified PHP files of the branch (`git diff --name-only --diff-filter=AM
  main..HEAD -- '*.php'`): no errors. Done per directory before each commit as well.
- `git diff --name-only main..HEAD`: `elanguages/` (4), `ehandlers/` (97: 85 modified — 28 + 57 in `vendor/` — and 12 added), `eadmin/` (9), `eweb/`
  (1), root (7: `class2.php`, `credits.php`, `error.php`, `page.php`, `thumb.php`, `user.php`, `usersettings.php`),
  `ecore/` (7), `eplugins/` (9: forum 2, pm 5, rss_menu 2) — plus `audit/` (this report).
- `git status` clean, no `.rej` / `.orig`.
- Branch `sync-upstream-2026-12-03` pushed; no merge, no PR, nothing pushed to `main`.
