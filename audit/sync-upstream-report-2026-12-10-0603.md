# Sync report (round 7) — e107-2.4.x-Lite ← e107inc/e107 master

## Baseline

| | |
|---|---|
| Lite `main` HEAD | `c68a00284c892b88d9f8041a460a239d3b6de8b5` (2026-12-08T11:57:30+01:00, "Merge pull request #123 from Jimmi08/sync-upstream-2026-12-08") — as expected; no `audit/` in `main` |
| Upstream `master` (new baseline) | `8e098c9c378225c8e0d1685e8f28fe4a89684258` (2026-12-10T11:28:43+13:00) |
| Previous baseline | `cc2d22cd3d31c9b509126e69002d82ce84ba1ac3` (2026-12-08T20:20:00+13:00) — an ancestor of the new baseline; 301 commits, 276 of them non-merge |
| Branch | `sync-upstream-2026-12-10` (created from `main`) |
| Version note | `eadmin/ver.php` stays `2.4.0.8 (git)` (§7.1); upstream did not change `ver.php` in this range. |

Rules: the same as in round 6. Files were processed with a 3-way merge (base = previous upstream `cc2d22cd3`, ours =
Lite, theirs = new upstream `8e098c9c3`, with the directory mapping). An unmarked file equal to the previous upstream
version ended up byte-identical to the new upstream version (checked with `cmp` for every such file). No added line
of the synced code carries an `e107_*` directory literal outside comments (checked on every file).

## Archive

Branch `audits-not-delete-me` already existed on `origin` when the run started (pushed by the stopped first round-7
session). Instruction: keep it, do not recreate or reset it, only verify. Verified: it points to
`a063107656e6d0e84c41fd9bc3b4dd443a9c20c2` ("audit: contact section"), `audit/` holds 13 files, including
`audit/sync-upstream-report-2026-12-08-0859.md` and `audit/upstream-prs.md`. The round 7 report and the updated
registry are added there in one commit after the sync branch (§8.3).

## Upstream PR #6895 (§7.0)

**Still open.** Head unchanged: `refs/pull/6895/head` = `b59be56ec4ce5a333e86bbdab96e4c3dbc561bf4`, not an ancestor of
`8e098c9c3` (`git merge-base --is-ancestor`), no merge commit for #6895 in `cc2d22cd3..8e098c9c3`. Marker kept
(`ehandlers/plugin_class.php:3016`, was `:3028`). Upstream changed `plugin_class.php` only in `manage_search()` /
new `unregisteredSearchAreas()` (`8b4ba48b4`), far from the marker; clean merge. No marker commit.

### Commits

| Commit | Scope |
|---|---|
| `97f5c9538` | sync(elanguages): align with upstream master 8e098c9c3 |
| `9ac1c7ace` | sync(ehandlers): align with upstream master 8e098c9c3 |
| `217542f3e` | sync(eadmin): align with upstream master 8e098c9c3 |
| `2441e1ab1` | sync(eweb): align with upstream master 8e098c9c3 |
| `20d97762a` | sync(ehandlers): add System/ExecutionLimit.php (STOP 1) |
| `a32c08d1a` | sync(root): align with upstream master 8e098c9c3 |
| `f24ce90a7` | sync(ecore): align with upstream master 8e098c9c3 |
| `0584d1ccd` | sync(eplugins/chatbox_menu): align with upstream master 8e098c9c3 |
| `cfce10f8c` | sync(eplugins/download): align with upstream master 8e098c9c3 |
| `9c9661e26` | sync(eplugins/featurebox): align with upstream master 8e098c9c3 |
| `9c13655f0` | sync(eplugins/forum): align with upstream master 8e098c9c3 |
| `283515f2a` | sync(eplugins/login_menu): align with upstream master 8e098c9c3 |
| `682bdb0f0` | sync(eplugins/navigation): align with upstream master 8e098c9c3 |
| `7cd397abf` | sync(eplugins/news): align with upstream master 8e098c9c3 |
| `b9f1c821d` | sync(eplugins/page): align with upstream master 8e098c9c3 |
| `0c9262b05` | sync(eplugins/pm): align with upstream master 8e098c9c3 |
| `bd20b2a04` | sync(eplugins/rss_menu): align with upstream master 8e098c9c3 |
| `9e32bd591` | sync(eplugins/siteinfo): align with upstream master 8e098c9c3 |
| `083f9d9bf` | sync(eplugins/tinymce4): align with upstream master 8e098c9c3 |
| `8054f02a5` | sync(eplugins/user): align with upstream master 8e098c9c3 |
| (next commit) | audit: sync report round 7, PR registry |

No commit for `ethemes/` (no upstream change) and for `eplugins/contact` (no upstream change).

### STOPs

| # | Where | What | Instruction / resolution |
|---|---|---|---|
| 1 | `ehandlers/System/ExecutionLimit.php` | upstream-only, new (`72ccb18ce` "refactor(file): set the execution limit only through ExecutionLimit"). Called by the synced `ehandlers/file_class.php`, `ehandlers/iphandler_class.php`, `eadmin/db.php`, `eadmin/fileinspector.php`, `eweb/js/plupload/upload.php`, `eplugins/forum/forum_class.php`, `forum_update.php`, `eplugins/pm/pm_class.php`; without it these end in a fatal error (class not found) | **add unchanged from upstream, no marker** — `20d97762a`, blob-identical, `php -l` clean |

Further decision during setup: `audits-not-delete-me` existed already → keep, verify only (see Archive).

### Upstream commit range `cc2d22cd3..8e098c9c3` (276 non-merge commits)

<details><summary>276 commits (short SHA, commit date, subject)</summary>

| Commit | Date | Subject |
|---|---|---|
| `f5df64f3e` | 2026-12-09 | test: render every search page test through Helper\SearchPage |
| `f7c9a5d9c` | 2026-12-09 | test: run the search tests' children through outputOfBootedCli() |
| `4a3f86791` | 2026-12-09 | fix(core): keep a command line caller's own identity constants quietly |
| `72ccb18ce` | 2026-12-09 | refactor(file): set the execution limit only through ExecutionLimit |
| `ae59e0ab2` | 2026-12-09 | fix(news): stop the active categories writing a system cache entry a second |
| `a044b5af3` | 2026-12-09 | test: put a pref override back in storage when a save stored it |
| `826978aaa` | 2026-12-09 | refactor: read text-only request parameters through getStringParam() |
| `5ed6255c7` | 2026-12-09 | fix(news): print a cached menu as the render that stored it |
| `f06f4aadb` | 2026-12-09 | test: open the script class pages through openAdminPage() |
| `e999fcd05` | 2026-12-09 | test: open the remaining admin pages through openAdminPage() |
| `129d7145f` | 2026-12-09 | test: fail a booted child's page when the child does not exit cleanly |
| `09ca94345` | 2026-12-09 | fix(comment): answer a refused comment with the page and its reason |
| `f3aa268d7` | 2026-12-09 | fix(comment): send a guest's name with the form once their session holds it |
| `3280ea404` | 2026-12-09 | fix(comment): take a guest's comment through the page's script on PHP 8 |
| `cc0ad6769` | 2026-12-09 | fix(download): take the comment a download page's form posts without JavaScript |
| `5f9aa5300` | 2026-12-09 | fix(comment): stop reading an unset edit id when a comment is entered |
| `6cd96018b` | 2026-12-09 | fix(download): read the listing's action, order and sort only as text |
| `f424741e3` | 2026-12-09 | feat(http): read a request parameter as text through one public reader |
| `87fc05a58` | 2026-12-09 | fix(download): open a listing with parts of its request missing without a warning |
| `a50f5732c` | 2026-12-08 | test: put back the render style a test's page or layout leaves behind |
| `24c8ffa8e` | 2026-12-08 | fix(comment): cache no comments page that shows a withheld comment |
| `3683ae648` | 2026-12-08 | test: put a kept preference row back in this process too |
| `7dc5972df` | 2026-12-08 | fix(comment): show a visitor only the waiting comments they entered |
| `dec763935` | 2026-12-08 | fix(comment): refuse a comment where the moderator's lock withholds the form |
| `97fa280ec` | 2026-12-08 | fix(unsubscribe): sign the unsubscribe link a notification gives, and refuse one without its signature |
| `e4285ff1f` | 2026-12-08 | fix(pm): serve an attachment through e_file::send() |
| `e07fa60bd` | 2026-12-08 | fix(unsubscribe): refuse an unsubscribe link whose email is not a string |
| `e5efe6962` | 2026-12-08 | fix(comment): never take a visitor for the member whose name they give |
| `a537c5d32` | 2026-12-08 | fix(admin_log): print a log entry's remarks without expanding shortcodes |
| `2a67e8532` | 2026-12-08 | fix(news,page): expand shortcodes in a related item's summary only when an administrator wrote it |
| `152b55ccf` | 2026-12-08 | fix(featurebox,rss_menu): hold a featurebox column to 1-100 items, and print a feed's self link as requested |
| `6672a612a` | 2026-12-08 | fix(news): render the Other News menus the same on every call |
| `5d5c46996` | 2026-12-08 | fix(model): read a tree's total from FOUND_ROWS() again when its query asks for it |
| `40e068357` | 2026-12-08 | fix(php): stop reading the render and debug menu arrays at a null offset |
| `a61a5b6d4` | 2026-12-08 | fix(featurebox): read an encoded & in every shortcode's parameters |
| `ecc44e545` | 2026-12-08 | fix(featurebox): read shortcode parameters that arrive as an array |
| `dc848dcdc` | 2026-12-08 | feat(system): lift the execution limit through the same class |
| `dfee17eec` | 2026-12-08 | fix(file): stop sending or uploading a file cutting the time limit |
| `247191b9f` | 2026-12-08 | fix(forum): keep the request's time limit through the recounts |
| `d44c742c8` | 2026-12-08 | feat(system): lengthen the execution limit through one class |
| `7482917e4` | 2026-12-08 | test(harness): fail a batch whose report will not load, and say why |
| `68be28c72` | 2026-12-08 | fix(class2): shorten what a PHP diagnostic's back trace holds |
| `4f9393d7c` | 2026-12-08 | test: set the unit suite's memory limit instead of taking Codeception's |
| `904e4cfe6` | 2026-12-08 | fix(shortcode): show named shortcode parameters under Shortcode Placement |
| `ede671371` | 2026-12-08 | fix(pm): stop a sent message cutting short the rest of the request |
| `316f7845a` | 2026-12-08 | fix(db): store a zero written to a todb column as "0" on every PHP version |
| `ec1b3b761` | 2026-12-08 | test(news): judge a cached entry's age from one second of the clock |
| `dee7f349d` | 2026-12-08 | fix(sitelinks): show a link with a blank class to everyone again |
| `2cd88c899` | 2026-12-08 | test(admin_ui): put $_GET back after each route permission map test |
| `7d99f8c3e` | 2026-12-08 | test(news): put back the $sc_style the login menu leaves |
| `84f724892` | 2026-12-08 | test(openid): hand the TLS fixture its certificate by its full path |
| `5e81dd971` | 2026-12-08 | test(acceptance): look for the login destination cookie under the site's path |
| `1fec74299` | 2026-12-08 | fix(search): list and count only the areas Admin > Search can name |
| `6cca05fad` | 2026-12-08 | test(db): look for user 1 anywhere in the backup's user rows |
| `23a740bc3` | 2026-12-08 | test(cron): give the two cron admin tests a task no other test can already hold |
| `3e94f544f` | 2026-12-08 | test(acceptance): look for the debug cookie and the return page under the site's path |
| `db16a0c25` | 2026-12-08 | test: open three admin pages through openAdminPage() |
| `a7737687f` | 2026-12-08 | fix(file): keep a language pack's own files out of the site's root folder |
| `88b09eb0b` | 2026-12-08 | fix(file): save a language pack download under a bare file name |
| `a60434a14` | 2026-12-08 | fix(file): take a GitHub archive's folder name from the archive |
| `1026ecebd` | 2026-12-08 | fix(file): move a GitHub archive's files one at a time, never a folder whole |
| `e5b039514` | 2026-12-08 | fix(language): say why a language pack could not be installed |
| `f026396e6` | 2026-12-08 | test(tinymce4): give the two editor tests one set of helpers |
| `a88a722e6` | 2026-12-07 | fix(chatbox_menu,userposts): keep the request address out of the pager's parameters |
| `949f52531` | 2026-12-07 | fix(redirection): decide the maintenance exemption on the script that runs |
| `3fc6a270e` | 2026-12-07 | fix(redirection): keep members-only mode for requests made by script |
| `9321cb2d1` | 2026-12-07 | fix(core): encode the query string a route hands a page |
| `0873b3451` | 2026-12-08 | test(install): read back the installer's boxes without Test\HtmlAttributes |
| `f94163acf` | 2026-12-07 | fix(install): show the database server's messages as text |
| `04afcece4` | 2026-12-07 | fix(install): encode the email address the administrator step shows again |
| `d13da6e4d` | 2026-12-07 | fix(install): encode the site name the preferences step shows again |
| `14c993f9f` | 2026-12-07 | fix(install): resume from the cookie on a page load only |
| `0d7cbd2ed` | 2026-12-07 | fix(install): take the installer's language only from its own list |
| `64e98ba65` | 2026-12-07 | test: lift a class out of install.php through one helper |
| `c65542380` | 2026-12-07 | fix(security): keep refusing a wrong token when csrf_enforce is 0 |
| `4f820a519` | 2026-12-07 | fix(form): keep a text area's content from ending the box |
| `479d6eac4` | 2026-12-07 | fix(marketplace): send the SOAP add-on calls to e107.org over HTTPS |
| `564b65ad7` | 2026-12-07 | fix(media): name a duplicate import after the cleaned name |
| `d94083559` | 2026-12-07 | fix(users): load a row action's account by the id its rule judged |
| `9bc8d4e7f` | 2026-12-07 | fix(newsletter): act only on the button names the legacy menu renders |
| `ee9fdd52d` | 2026-12-07 | fix(form): list a member named after a constant by their name |
| `ddc78dfca` | 2026-12-07 | fix(pm): print a new message's subject as stored in its notice email |
| `805db2003` | 2026-12-07 | test(mail): compare testMsgHTML's plain text in PHPMailer's line ending |
| `fdfd669a8` | 2026-12-07 | fix(mail): embed only the site's own images in an HTML mail |
| `0437da95e` | 2026-12-07 | fix(newsfeed): store the description a feed gives as a guest's text |
| `03e2bf760` | 2026-12-07 | fix(newsfeed): print a feed's description on the feed list as text |
| `48171ab19` | 2026-12-03 | test(newsfeed): fetch a feed whose description is not text |
| `18a82bd02` | 2026-12-03 | fix(newsfeed): render a feed field that is not text as empty |
| `f2c65be4a` | 2026-12-08 | test(tinymce4): expect the engine test's plugin scripts with the cache token |
| `0f5576074` | 2026-12-07 | test(page): give the related pages test the Meta image column |
| `d729b1fc4` | 2026-12-03 | test(openid): say only PHP's own server is missing when the fixture skips |
| `a4a91e0a9` | 2026-12-03 | test(url): route the front page check through the child-process runner |
| `397f57bd5` | 2026-12-03 | test(thumbnail): forget the restricted-media index after restricting the item |
| `84b127960` | 2026-12-03 | test(language): open the debug listing from the address bar |
| `43a663640` | 2026-11-27 | fix(banner): refuse a client sign-in with an empty login or password |
| `96789add7` | 2026-11-27 | fix(user): clear only the photo of the member whose profile it is |
| `f71309d4c` | 2026-11-27 | fix(userposts): let the member list's refusal stand when the forum search is posted |
| `015566f4c` | 2026-11-27 | fix(user): list members only for visitors the member list admits |
| `631b24e9c` | 2026-11-27 | fix(admin): drop a malformed batch id rather than rewrite it |
| `963cc5617` | 2026-11-27 | fix(users): refuse a class change that is not a list of class ids |
| `2c7854258` | 2026-11-27 | fix(users): judge a user class batch by the classes it writes |
| `582bca86c` | 2026-12-07 | fix(notify): register plugin notifications only under a plain id from a notifying plugin |
| `27e89a42f` | 2026-11-07 | fix(cache): clear WebP thumbnails with the rest of the image cache |
| `c923c0ef3` | 2026-11-07 | fix(thumb): keep caller-dependent thumbnails out of a cache the web server serves |
| `fd21a2f84` | 2026-11-27 | fix(newsletter): open only the form pages from the default admin route |
| `2e7b31195` | 2026-10-31 | fix(import): never let a user import remove an account it is not writing |
| `23141e423` | 2026-12-01 | fix(social): sign in and sync only the account a social sign-in accepted |
| `a5cb4fefc` | 2026-11-27 | fix(pm): hold a block when a message is sent to a whole class |
| `5fe553dad` | 2026-11-27 | fix(pm): hold a block when a send to several members names the blocker |
| `8873d2aeb` | 2026-11-27 | fix(pm): hold every send to the class limits the send form applies |
| `8b4ba48b4` | 2026-11-27 | fix(plugin): register a plugin's search areas when it is installed |
| `b17eb85c2` | 2026-11-27 | fix(user): answer the members search only for visitors the member list answers |
| `fc5fba100` | 2026-11-27 | fix(chatbox): keep blocked messages out of the chatbox search |
| `2cadfe4bc` | 2026-11-23 | fix(usersettings): ask before deleting an account, and only where allowed |
| `5f6c034d8` | 2026-11-23 | fix(users): resend an activation email only to an account awaiting it |
| `4889f9842` | 2026-11-23 | fix(usersettings): delete an account only for its own confirmation code |
| `b50dbd700` | 2026-11-23 | fix(signup): activate only the pending account a link names, by its exact code |
| `6b8bfd735` | 2026-10-30 | refactor(core): read stored PHP-serialised columns through e107::unserialize() |
| `e7cd470bc` | 2026-12-03 | test: start the shared fixture server's own PHP server alone |
| `8cc775d7c` | 2026-11-22 | test(pm): build the admin message list test's table through pm_fixture |
| `f9808ef9d` | 2026-11-22 | test(users): add Forum Moderators, not Main Admin, in the class guard tests |
| `b128d20b0` | 2026-11-07 | test(debug): read the SQL analysis as a main administrator |
| `71cf65da4` | 2026-11-07 | test(db): ask for the showsql listing the way a typed address does |
| `9d58e357d` | 2026-10-31 | test(media): switch the debug messages on with the cookie, not the address |
| `7fb368f2b` | 2026-10-31 | test(media): take the upload administrator's token from a page they may still open |
| `617e45780` | 2026-11-22 | fix(social): let only a main administrator choose a provider's server |
| `513505c50` | 2026-11-22 | fix(social): sign an OpenID visitor in only as the identity vouched for |
| `163d4596b` | 2026-11-22 | test: share the unit suite's fixture server |
| `d7b3aad01` | 2026-12-08 | fix(user): build an extended field's checks when it stores no validation settings |
| `6cb24ac7f` | 2026-12-08 | fix(cron): bound a schedule's ranges when it is read and when it is saved |
| `65cd3de18` | 2026-12-08 | fix(header): keep a page title made from stored text inside <title> |
| `e992079a1` | 2026-12-08 | fix(parser): print a glyph's name and options as text of its attributes |
| `c597ed974` | 2026-12-08 | fix(update): take the classes no account may hold out of stored class lists |
| `fe5df44b7` | 2026-12-08 | fix(url): include a route's file only when it names one in the site |
| `c6090f059` | 2026-12-08 | fix(parser): keep an icon's title and aria attributes beside its class |
| `889a90095` | 2026-12-08 | fix(banner): print a client's name and login as text wherever they show |
| `427cf9640` | 2026-12-08 | fix(banner): print code banners only from the banners folder, never .php ones |
| `415c1a812` | 2026-12-08 | fix(form): write the legacy form's text and password values as attribute values |
| `c5b173872` | 2026-12-08 | fix(alt_auth): open the method pages only to the plugin's administrators |
| `de255ba6d` | 2026-12-08 | fix(admin): store only the permission codes the permission list defines |
| `08bcea96f` | 2026-12-08 | fix(userclass): keep No One and the admin classes out of every account's class list |
| `99dfe5f89` | 2026-12-07 | fix(frontpage): run a front page as a file only when it names one in the site |
| `3da0a19c8` | 2026-12-07 | feat(admin): word the permission descriptions so they cannot be misread |
| `696db7569` | 2026-12-07 | fix(menus): store a menu's settings as its configuration declares them |
| `1ed7b46ef` | 2026-11-22 | fix(ranks): keep a rank's name inside its image's alt and title |
| `eb8dec92c` | 2026-11-22 | fix(user-extended): show a Checkboxes field's ticked values as text |
| `a5f0f3e89` | 2026-11-22 | fix(page): print a custom menu's button text as text |
| `3a8b778cc` | 2026-11-22 | fix(comments): print a comment's author name as text |
| `a57314df0` | 2026-11-22 | fix(mailout): show a mail's title and subject on the send screen as text |
| `60446bdeb` | 2026-11-22 | fix(admin_log): list an entry's title and remarks link as stored text |
| `b23df28cb` | 2026-11-22 | fix(cron): name the task it ran as text |
| `d1ae420b4` | 2026-11-22 | fix(notify): print a stored address in its box as text |
| `8328a4f97` | 2026-11-22 | feat(admin): say what each administrator permission grants |
| `d4390c6f2` | 2026-11-22 | docs(security): name the administrator permissions that are trusted by design |
| `b0b02740d` | 2026-11-22 | fix(forum): list a reported post's issue text as its author saved it |
| `9b288a35d` | 2026-11-22 | fix(forum): print the Forum Title as its author saved it |
| `4b949228b` | 2026-11-22 | fix(download): stop answering the upload settings form it no longer shows |
| `a5ff14e13` | 2026-11-22 | fix(media): keep the stored upload size limit inside its attribute |
| `62bac9df7` | 2026-11-22 | fix(download): keep the recent-days setting inside its field |
| `8bc2abea3` | 2026-11-22 | fix(download): store the download-denied message as its author may post it |
| `27d85301b` | 2026-11-22 | fix(download): list an inactive download's addresses as text |
| `848a8a315` | 2026-11-22 | fix(download): keep a stored file size inside the edit form's size field |
| `148f64e24` | 2026-11-22 | fix(admin_ui): print a tree list's stored names as HTML |
| `d772e9d1f` | 2026-11-22 | fix(download): print a download's names as their author saved them |
| `843c47324` | 2026-11-22 | fix(import): store a feed's items as the importing administrator's post |
| `5e41dd2bc` | 2026-11-22 | fix(pm): print the private messaging menu's title as text |
| `89345105a` | 2026-11-22 | fix(newsletter): print an issue's number in the archive as text |
| `2ab2741a1` | 2026-11-22 | fix(newsletter): caption Mailout's newsletter choices with their titles as text |
| `5df8f81d0` | 2026-11-22 | fix(newsletter): print stored titles and issue numbers as text in the admin lists |
| `357e9360b` | 2026-11-22 | fix(rss_menu): print a feed's URL in the admin list as its stored HTML |
| `d720eda47` | 2026-11-22 | fix(newsfeed): print a feed's image in the admin list as its stored HTML |
| `cfd0e45d1` | 2026-11-22 | fix(newsfeed): print a feed's name on the feed pages as HTML |
| `ee41c2d23` | 2026-11-22 | fix(gallery): write the prettyPhoto hook only when it is an attribute name |
| `33cce999c` | 2026-11-22 | fix(gallery): print a caption and description as the author saved them |
| `c4dbea276` | 2026-11-22 | fix(gsitemap): print a link's type on the HTML sitemap as text |
| `8a65fc98c` | 2026-11-22 | fix(featurebox): print a category's title in the delete warning as HTML |
| `28b2e3b56` | 2026-11-22 | fix(faqs): print a category's title in the search results as HTML |
| `745d77666` | 2026-11-22 | fix(admin_ui): store an option kept per language at its saver's level |
| `5101b672f` | 2026-11-22 | fix(chatbox): keep the scrolling layer's height a number |
| `4242c03a7` | 2026-11-22 | fix(shortcodes): print the {ICONPICKER} id and icons as text wherever they land |
| `f861d225d` | 2026-11-22 | fix(admin): save the shared dashboard only for those who alter site prefs |
| `e59305e1f` | 2026-11-22 | fix(meta): show the saved copyright and author as their fields' values |
| `df701154b` | 2026-11-22 | fix(meta): print the site description and keywords as their tags' content |
| `6a111a968` | 2026-11-22 | fix(form): print an admin list file column's name as text |
| `f0f616860` | 2026-11-22 | fix(parser): return only class-only icon markup from toIcon() as it is |
| `e5b40ccc1` | 2026-11-22 | feat(news): add visibleToClasses() to master, as release/v2.3.x has it |
| `3a43da896` | 2026-11-22 | fix(news): rebuild a cached news list once an item's dates pass |
| `9b9a87d00` | 2026-11-22 | fix(tagcloud): keep a cached cloud to the classes it was built for |
| `c51297f35` | 2026-11-22 | fix(news): hold every news reader to the one visibility rule |
| `ed6224275` | 2026-11-22 | fix(news): list news items elsewhere by the news pages' own rule |
| `f4cb4d867` | 2026-11-22 | fix(news): give the featurebox news source each item's image |
| `e62e94c98` | 2026-11-22 | refactor(database): name hand-written placeholders in SqlFragment |
| `2a092fda7` | 2026-11-08 | fix(page): name a book or chapter only to a visitor who may see it |
| `492514a3c` | 2026-11-07 | fix(comments): count a page password of spaces as a password |
| `64a1234b9` | 2026-11-07 | fix(page): keep password-protected pages out of the pages search |
| `7dea12712` | 2026-11-07 | fix(userclass): refuse a blank or named class rule as check_class() does |
| `4aca92753` | 2026-11-07 | fix(form): keep the related list's types when no limit is given |
| `45811e7f1` | 2026-11-07 | fix(page): leave password-protected pages out of the related list |
| `0eb308d90` | 2026-11-07 | fix(page): describe a custom page only to a visitor who may read it |
| `105cb8db1` | 2026-11-07 | fix(admin): keep the saved values out of a refused save's log entry |
| `cc7b35aa0` | 2026-11-07 | fix(users): leave the email login hash out of the user export |
| `800c3c46a` | 2026-11-07 | perf(token_injector): insert the meta tag with one substr_replace() |
| `5d93b8cdf` | 2026-11-07 | perf(token_injector): reuse the field decision for a repeated form tag |
| `81ec0f50a` | 2026-11-07 | perf(token_injector): read a form's method and action in one bounded match |
| `5788e854d` | 2026-11-07 | perf(token_injector): send ordinary tags straight past the special branches |
| `d4fd77767` | 2026-11-07 | fix(token_injector): refuse an action whose address may decode further |
| `461f0ea4a` | 2026-11-07 | chore(plugin): retire the older list of plugins on e107.org |
| `6d8b0c490` | 2026-11-07 | fix(token_injector): read a form's method and action attribute by attribute |
| `104607da5` | 2026-11-07 | fix(token_injector): give no token to a form a browser never opens |
| `ebfa0fb04` | 2026-11-07 | perf(token_injector): keep the form token pass linear in the page size |
| `e5d43456a` | 2026-11-07 | refactor(related): match related keywords with findAnyInSet() |
| `0bf916c5e` | 2026-11-07 | fix(banner): match related keywords whole, as stored |
| `fd4f76395` | 2026-11-07 | fix(page): relate pages through whole keywords as stored |
| `0900b2bdc` | 2026-11-07 | fix(news): list news items only inside their start and end dates |
| `acd944ca3` | 2026-11-07 | fix(email): e-mail only the news items the sender may read |
| `7c7c0c16d` | 2026-11-07 | fix(admin): show a member's row and secrets in debug to main admins only |
| `feeec7bcb` | 2026-11-07 | fix(debug): show queries, the registry and traces to main admins only |
| `1a614c6db` | 2026-12-07 | fix(debug): list queries for showsql only on a request from this site |
| `ae2814a62` | 2026-11-07 | fix(mailout): leave editing a queued recipient to the main administrator |
| `af34d1c5d` | 2026-10-31 | fix(mailout): keep only plain values posted for a mail's other fields |
| `aa9be364e` | 2026-10-31 | fix(mailout): preview a recipient's mail with example credentials |
| `755aea890` | 2026-10-31 | fix(mailout): drop the per-recipient values column from the recipient list |
| `7b39029a9` | 2026-10-31 | fix(signup): leave the activation key out of the signup audit entry |
| `6d826fc3a` | 2026-12-07 | fix(log): mask credentials in admin log entries built from arrays |
| `02753b13b` | 2026-10-31 | fix(debug): honour a debug level only from this site or with its token |
| `de25a36c4` | 2026-10-31 | fix(admin): encode the admin page's body id |
| `e77be6663` | 2026-10-31 | fix(users): keep credentials out of a DB Table Field's choices |
| `a5839312c` | 2026-10-31 | fix(users): refuse an extended field's include text that can run script |
| `ee8679ca9` | 2026-10-31 | fix(menus): keep only a layout name's letters, digits, - and _ |
| `5723efb71` | 2026-10-31 | fix(forum): read a forum's page number as a number |
| `74620c9f7` | 2026-10-31 | fix(users): keep members' activation keys out of the user list |
| `e95367002` | 2026-11-07 | fix(users): limit a user moderator to moderation and name corrections |
| `848e8f201` | 2026-11-07 | fix(admin_ui): offer a field batch only to an administrator who may write the field |
| `9cd9ed008` | 2026-10-31 | fix(admin_ui): leave a route the permission map does not name to main administrators |
| `348f8daa2` | 2026-10-31 | fix(users): give the user list and editor the permissions that manage users |
| `eaa4124df` | 2026-10-30 | fix(download): move an upload only from the upload folder into the download folders |
| `a2907c835` | 2026-10-30 | fix(media): print what an import file's XML sidecar says as text |
| `ce230a962` | 2026-10-30 | fix(download): delete a deleted download's media file only inside the media folder |
| `acfe50b61` | 2026-11-22 | fix(upload): act on an upload's stored files only inside the upload folder |
| `3d63e572f` | 2026-10-30 | fix(upload): tidy a refused submission's files from the upload folder |
| `3a5c05a96` | 2026-10-30 | fix(class2): print the site address redirect's destination as text |
| `b17b2203d` | 2026-10-30 | fix(fpw): answer a reset request for text that is not an address as a miss |
| `ee3a98706` | 2026-10-30 | fix(user): load a user by the integer its id names |
| `baeaca867` | 2026-10-30 | fix(log): keep password hashes out of the user audit log |
| `9f7f50b3d` | 2026-10-30 | fix(xml): keep the site's secrets out of packages |
| `f68dbda4d` | 2026-10-30 | fix(user): show an extended field only to a viewer in its read class |
| `0056fbda5` | 2026-10-30 | fix(fpw): leave the reset code and the new password out of the audit log |
| `124d75f7d` | 2026-10-30 | fix(mail): act on a bounce only when it names mail this site signed |
| `f1e7989ac` | 2026-10-30 | fix(db_debug): print each query in the SQL analysis panel as text |
| `0446a24cb` | 2026-10-30 | fix(admin_ui): print a list's request text in its debug lines as text |
| `d130a885f` | 2026-11-07 | fix(db): show each query in the legacy driver's listing as text |
| `44458c295` | 2026-10-30 | fix(db): show each query in the showsql listing as text |
| `1b051a4ec` | 2026-10-30 | fix(user-extended): show a text or textarea field's value as text |
| `fee26f6d2` | 2026-10-30 | fix(media): show the picker's request values as text in its markup |
| `cf5b4b4d2` | 2026-10-30 | fix(faqs): show a searched term on the FAQ page as text |
| `63759c8c6` | 2026-10-30 | fix(user): print a radio field's choices as they were stored |
| `132b43596` | 2026-10-30 | fix(forum): write the post author into the delete handler as a JS string |
| `a4b6651b6` | 2026-12-07 | fix: print a stored display name as text where members are listed |
| `95a855271` | 2026-10-30 | fix(user): refuse a social sign-in's display name with tags |
| `a8e39cb4e` | 2026-10-30 | fix(forum): withhold a forum whose category sits in one the caller may not read |
| `769b78bd9` | 2026-10-30 | fix(links): fill a shortcode into a link address as text of the address |
| `541274ed7` | 2026-10-30 | fix(users): give an extended text field the text stored for it |
| `45a606983` | 2026-12-07 | fix(form): give the remaining editor boxes their stored text as text |
| `9291b2172` | 2026-12-07 | fix(form): give the rich-text editor an editor box's stored text as text |
| `7a67f1678` | 2026-12-07 | fix(forum): keep a quote from making the [html] marker |
| `608b6b9c8` | 2026-12-07 | fix(forum): give the rich-text editor a quoted post to decode once |
| `090d17d52` | 2026-12-07 | fix(tinymce4): keep the entities of HTML the editor already holds |
| `1e6c97955` | 2026-12-07 | fix(tinymce4): expand a bbcode inside an attribute encoded for it |
| `30cf754fa` | 2026-12-07 | fix(forum): read the [html] marker where the editor's converter reads it |
| `4c33ddfe1` | 2026-12-07 | fix(parser): keep the percent escapes of text stored as HTML in a form |
| `8935764f7` | 2026-10-22 | fix(media): keep a remote import's file inside the import folder |
| `160d61fe9` | 2026-10-22 | fix(media): check the type of the file a remote import stores |
| `7fa3490cb` | 2026-10-22 | fix(media): serve the media tree's documents so a browser runs no script in them |
| `bfc269341` | 2026-10-23 | fix(media): keep image.php's avatar handlers to the Media Manager |
| `2f58feeba` | 2026-10-23 | fix(media): decide the Media Manager's permission on the route it runs |
| `64ba55016` | 2026-10-22 | test(media): seed media library rows through one fixture |

</details>

## 1. elanguages/ (← e107_languages/)

- One-sided files: none.
- **Replaced (unmarked), 8 files:** `English/English.php`, `English/admin/lan_administrator.php`, `English/admin/lan_cron.php`, `English/admin/lan_language.php`, `English/admin/lan_prefs.php`, `English/admin/lan_users.php`, `English/admin/lan_users_extended.php`, `English/lan_usersettings.php`.
- Merged around markers: none. Skipped no-target changes: none.

## 2. ehandlers/ (← e107_handlers/)

- **One-sided files — STOP 1:** upstream-only `System/ExecutionLimit.php` (see the STOP table). **Instruction: add** — `20d97762a`.
- The six `search/*` files of §7.3 stay deleted (not in upstream either). `Shims/Internal/ParseErrorTrait.php`: not in upstream, not in Lite.
- **Replaced (unmarked), 57 files:** `Admin/DismissRequest.php`, `Database/ConnectionTrait.php`, `Database/SqlFragment.php`, `Http/Request.php`, `Outbound/Endpoints.php`, `Security/SealedToken.php`, `Userclass/Membership.php`, `admin_log_class.php`, `admin_ui.php`, `application.php`, `cache_handler.php`, `comment_class.php`, `cron_class.php`, `db_debug_class.php`, `debug_handler.php`, `e_customfields_class.php`, `e_db_pdo_class.php`, `e_marketplace.php`, `e_parse_class.php`, `e_ranks_class.php`, `e_render_class.php`, `e_signup_class.php`, `e_thumbnail_class.php`, `file_class.php`, `form_handler.php`, `iphandler_class.php`, `js_manager.php`, `login.php`, `mail.php`, `mail_manager_class.php`, `mailout_admin_class.php`, `menu_class.php`, `menumanager_class.php`, `model_class.php`, `mysql_class.php`, `news_class.php`, `notify_class.php`, `online_class.php`, `pref_class.php`, `redirection_class.php`, `search/comments_download.php`, `search/comments_news.php`, `search/comments_page.php`, `search/search_comment.php`, `session_handler.php`, `shortcode_handler.php`, `sitelinks_class.php`, `token_injector_handler.php`, `user_extended_class.php`, `user_handler.php`, `user_model.php`, `user_select_class.php`, `userclass_class.php`, `vendor/README.md`, `vendor/hybridauth/hybridauth/src/Provider/Steam.php`, `vendor/hybridauth/hybridauth/src/Thirdparty/OpenID/LightOpenID.php`, `xml_class.php`.
- **Merged around markers:**
  - `e107_class.php` — taken: class map entry `e107_debug` → `{e_HANDLER}debug_handler.php` (present in Lite),
    `blockScriptExecution()` only with `e_MOD_REWRITE`, `encodeRequestUrl()` made public. `coreUpdateAvailable()`:
    no upstream change; the marker `// LITE MODIFICATION: no phone-home.` and `return false;` stay first. The file
    differs from upstream only by the mapped directory arrays and the marker lines (as before).
  - `media_class.php` — taken: `predicateOrBlank()`, `rawurlencode()` in the image selector URL, JS/attribute
    encoding of the tag id, the import rename via `pathinfo($newpath)`. Marker `:612` (`media_category ASC` dropped
    from the default order) untouched; upstream did not change that line.
  - `plugin_class.php` — see #6895 above.
- Skipped no-target changes: none.

## 3. eadmin/ (← e107_admin/)

- **One-sided files (decided in earlier rounds, decision kept):** upstream-only
  `includes/{categories,classis,combo,compact,tabbed}.php` not added; Lite-only `includes/dashboard.php` kept
  (not synced, §7.8).
- **Replaced (unmarked), 22 files:** `admin_log.php`, `comment.php`, `cpage.php`, `cron.php`, `db.php`, `fileinspector.php`, `footer.php`, `header.php`, `image.php`, `language.php`, `mailout.php`, `menus.php`, `meta.php`, `notify.php`, `prefs.php`, `search.php`, `ugflag.php`, `update_routines.php`, `upload.php`, `userclass2.php`, `users.php`, `users_extended.php`.
- **Merged around markers:**
  - `includes/infopanel.php` — taken: the only upstream hunk, in `savePref()` (active code, not under `//LITE-SKIP`):
    a shared dashboard pref is saved only for an admin with perm `1`. All 41 `//LITE-SKIP` lines and the two
    `LITE MODIFICATION` lines unchanged.
  - `newspost.php` — taken: route perms for `grid`/`filter`/`inline`/`sort`/`sub/*`, the `submitnews_name` method,
    `_handleListBatch()` clearing the cache, the cache keys, attribute encoding of author names, `richTextValue()` in
    the body field. The two `#84` markers (`:689`, `:726`) untouched.
  - `plugin.php` — taken: removal of the unused `listoldPage()` (−154 lines). Markers `:87`, `:104`, `:172`, `:888`
    untouched.
- **§7.1:** `ver.php` kept; no upstream change in this range.
- **§7.4:** `online/refused` alias still not added (Lite keeps it absent; upstream unchanged here). `flexpanel.php`: no
  upstream change. `privacy.php`: no upstream change.
- Skipped no-target changes: none.

## 4. eweb/ (← e107_web/)

- One-sided files: none (`js/chap_script.js`, `js/core/settings.jquery.php` stay deleted, not in upstream).
- **Replaced (unmarked), 1 file:** `js/plupload/upload.php` (uses `ExecutionLimit`, STOP 1).

## 5. Root

- **One-sided files (decided in §7.2):** upstream-only `.editorconfig`, `.gitattributes`, `banner.php`,
  `composer.json`, `composer.lock`, `download.php`, `email.php`, `gsitemap.php`, `online.php`, `print.php`,
  `request.php`, `search.php`, `submitnews.php`, `top.php`, `unsubscribe.php`, `upload.php` not added (upstream changed
  `email.php`, `gsitemap.php`, `online.php`, `request.php`, `top.php`, `unsubscribe.php`, `upload.php` in this range;
  not taken). Lite-only `README.sk.md`, `README_links.md`, `REGISTRY-RULES.md` kept. `README.md`, `.gitignore`,
  `e107.robots.txt`, `LICENSE`, `contact.php`: unchanged upstream.
- **Replaced (unmarked), 7 files:** `comment.php`, `cron.php`, `fpw.php`, `signup.php`, `user.php`, `userposts.php`,
  `usersettings.php`.
- **Merged (unmarked, directory mapping only):** `class2.php` — the two mapped defaults (`ehandlers/`, `eplugins/`,
  `:163`, `:168`) kept; no other difference to upstream.
- **Merged around markers:** `page.php` — taken: `use e107\Http\Request;`, chapter breadcrumb guard,
  `predicateOrBlank()`, meta tags only for an authorised page, `Request::getStringParam()` for the page password and
  cookie, `'title'` dropped from `pageOutput`. The `/* LITE MODIFICATION  fix for 404 page */` block (`:735`)
  untouched.
- **§7.2 — `install.php`:** Lite version kept. Upstream changes since the previous baseline:
  - `0d7cbd2ed`, `d13da6e4d`, `04afcece4`, `f94163acf`, `14c993f9f` — **ported** after the sync by instruction;
    see "install.php: upstream fixes ported" at the end of this report. No upstream `install.php` change of this
    range is left untaken.

## 6. ecore/ (← e107_core/)

- **One-sided files decided in §7.5:** Lite-only `override/url/news/sef_url.php`,
  `override/url/usersettings/{index.html,sef_url.php,url.php}`,
  `templates/bootstrap5/{login,membersonly,signup,user}_template.php` kept; upstream-only
  `templates/bootstrap4/user_template.php` not ported; `shortcodes/batch/submitnews_shortcodes.php`,
  `templates/submitnews_template.php`, `shortcodes/single/{news_categories,news_category,newsfile,newsimage}.sc`,
  `templates/legacy/*` (5 files) pending, not added (upstream changed `news_categories.sc`; not taken). No other
  one-sided file.
- **Replaced (unmarked), 14 files:** `bbcodes/textarea.bb`, `controllers/index/index.php`, `controllers/system/xup.php`, `shortcodes/batch/comment_shortcodes.php`, `shortcodes/batch/navigation_shortcodes.php`, `shortcodes/batch/news_shortcodes.php`, `shortcodes/batch/page_shortcodes.php`, `shortcodes/batch/user_shortcodes.php`, `shortcodes/single/iconpicker.php`, `shortcodes/single/imageselector.php`, `shortcodes/single/sublinks.php`, `shortcodes/single/user_extended.php`, `templates/footer_default.php`, `templates/header_default.php`.
- **Merged around markers:** `shortcodes/batch/admin_shortcodes.php` — taken: the debug menu links with
  `e107_debug::linkToken()` (`ehandlers/debug_handler.php:177`, present) and the `null` guard on the shortcut. The
  whole-method marker of `sc_admin_logo()` (`:696`) and the external links marker with `if(false /* getperms('0') */)`
  (`:2405–2406`) unchanged; upstream did not touch `sc_admin_logo()`, so its revert condition is not met.
- `templates/admin_icons_template.php`, `xml/default_install.xml`: no upstream change.
- Skipped no-target changes: none.

## 7. ethemes/ (← e107_themes/)

- No upstream change in `e107_themes/` in this range. `_blank`, `voux`: skipped. `backend` (Lite-only): not synced.
  `ethemes/index.html`: kept.
- `bootstrap3`, `bootstrap5`: file lists identical to upstream; the only content differences are the two mapped
  `eadmin/admin.php` lines in `bootstrap3/install/install.xml` and `bootstrap5/install/install.xml` (as before).
  **Changed:** none. **Deleted:** none. **Added:** none. No commit.
- §7.8 checked in `main` before the run, all as described: `ethemes/backend/theme_shortcodes.php:274–276` (logout link
  with `e-token`), `admin_shortcodes.php` (`if(false /* getperms('0') */)`), `eadmin/includes/infopanel.php`
  (`renderFeedTabs()` and the feeds under `//LITE-SKIP`, 41 lines before and after), `eadmin/admin.php:60` whitelist
  marker, `rss_menu/rss.php` three markers, and the four Lite-only files (present, unchanged against `main`).

## 8. eplugins/ (← e107_plugins/)

### Plugins in both Lite and upstream

No plugin has a one-sided file.

| Plugin | Result |
|---|---|
| chatbox_menu | Replaced (unmarked): `admin_chatbox.php`, `chat.php`, `chatbox_menu.php`, `chatbox_menu_shortcodes.php`, `e_list.php`, `e_search.php`, `languages/English/English_global.php`. `plugin.xml` unchanged. |
| contact | No upstream change. |
| download | Replaced (unmarked): `admin_download.php`, `download.php`, `download_shortcodes.php`, `e_list.php`, `e_rss.php`, `e_search.php`, `handlers/category_class.php`, `handlers/download_class.php`, `includes/admin.php`, `languages/English/English_global.php`, `plugin.xml`. `plugin.xml` 1.3.1, date only. |
| featurebox | Replaced (unmarked): `admin_config.php`, `e_shortcode.php`, `featurebox_menu.php`, `includes/item.php`, `languages/English_global.php`, `plugin.xml`. `plugin.xml` 1.3, date only. |
| forum | Replaced (unmarked): `e_list.php`, `e_print.php`, `e_search.php`, `forum.php`, `forum_admin.php`, `forum_attachments.php`, `forum_class.php`, `forum_post.php`, `forum_setup.php`, `forum_stats.php`, `forum_viewforum.php`, `forum_viewtopic.php`, `newforumposts_menu.php`, `plugin.xml`, `shortcodes/batch/forum_shortcodes.php`, `shortcodes/batch/post_shortcodes.php`, `shortcodes/batch/stats_shortcodes.php`, `shortcodes/batch/view_shortcodes.php`, `shortcodes/batch/viewforum_shortcodes.php`. Merged (unmarked, mapped literals kept): `forum_update.php` (`efiles/public` in a text line), `languages/English/English_global.php` (`eplugins/forum/…` example URLs). `plugin.xml` 2.3.1, date only. |
| login_menu | Replaced (unmarked): `login_menu.php`. |
| navigation | Replaced (unmarked): `navigation_menu.php`, `plugin.xml`. **Version 1.0 → 1.0.1.** |
| news | Replaced (unmarked): `e_featurebox.php`, `e_gsitemap.php`, `e_related.php`, `e_rss.php`, `e_search.php`, `e_sitelink.php`, `latestnews_menu.php`, `news.php`, `news_archive_menu.php`, `news_carousel_menu.php`, `news_categories_menu.php`, `news_months_menu.php`, `other_news2_menu.php`, `other_news_menu.php`, `plugin.xml`. `plugin.xml` 1.0.2, date only. |
| page | Replaced (unmarked): `e_related.php`, `e_search.php`, `e_shortcode.php`, `e_sitelink.php`, `plugin.xml`. `plugin.xml` 1.0.3, date only. |
| pm | Replaced (unmarked): `admin_config.php`, `languages/English_global.php`, `plugin.xml`, `pm.php`, `pm_class.php`, `pm_menu.php`, `pm_shortcodes.php`. `plugin.xml` 3.3, date only. |
| rss_menu | Replaced (unmarked): `admin_prefs.php`, `e_rss.php`, `plugin.xml`. Merged around markers: `rss.php` — the two `atom:link` / Atom `self` links now use `toRssForAuthor(…, 0)`; the three Lite markers (`:533`, `:575`, `:723`) untouched. `plugin.xml` 1.4.2, date only. |
| siteinfo | Replaced (unmarked): `counter_menu.php`, `plugin.xml`. **Version 1.0.1 → 1.0.2.** |
| tinymce4 | Replaced (unmarked): `plugins/e107/parser.php`, `plugins/e107/plugin.js`. Merged (unmarked): `wysiwyg_class.php` — keeps the two Lite comment lines with `eplugins/tinymce4/admin_config.php`. `engines/`: no upstream change. `plugin.xml` unchanged. |
| user | Replaced (unmarked): `e_dashboard.php`, `e_mailout.php`, `e_search.php`, `plugin.xml`, `usertheme_menu.php`. **Version 1.0 → 1.0.1.** |

**Plugin version changes and upgrade needs:** `navigation` 1.0 → 1.0.1, `siteinfo` 1.0.1 → 1.0.2, `user` 1.0 → 1.0.1.
All three are `installRequired="false"` and have no SQL file and no `*_setup.php` change in this range (the
`navigation` and `siteinfo` changes are one line each in `navigation_menu.php` / `counter_menu.php`; `user` changes
`e_dashboard.php`, `e_mailout.php`, `e_search.php`, `usertheme_menu.php`). No DB change; existing sites need no plugin
upgrade step (the admin may show the version difference until the plugin directory is rescanned). All other changed
`plugin.xml` files change only the date.

### forum: dependencies (changes since the previous round only)

- New: `\e107\System\ExecutionLimit::extend()` in `forum_class.php` and `forum_update.php` (STOP 1, added).
- New core methods used: `e_form::richTextValue()`, `e_form::asTextareaContent()`, `e_parse::htmlAsWritten()`
  (all new upstream in this range; present in the synced `ehandlers/`). Wider use of `e_parse::attributeValue()`,
  `toJsString()`, `e_form::storedTextAsHtml()`, `QueryBuilder::selectAs()` (already present).

### pm: dependencies (changes since the previous round only)

- New: `ExecutionLimit::extend()` in `pm_class.php` (STOP 1, added).
- An attachment is now served through `e_file::send()` (`ehandlers/file_class.php:2549`, present), `e4285ff1f`.
- New core method used: `e_form::asTextareaContent()` (present). New plugin-internal helpers (`textForTheMail()`,
  `classLimitsAllow()`, `withoutBlockers()`, `permittedRecipients()`) are inside the plugin.

### chatbox_menu: dependencies (changes since the previous round only)

- Only wider use of `e_parse::attributeValue()` (present). No new dependency.

### Skipped (report only)

- `githubSyncLite` (Lite-only) — skipped by §7.
- Upstream-only plugins skipped by §7: `_blank`, `admin_menu`, `alt_auth`, `banner`, `blogcalendar_menu`,
  `comment_menu`, `faqs`, `gallery`, `gsitemap`, `hero`, `import`, `linkwords`, `list_new`, `newforumposts_main`,
  `newsfeed`, `newsletter`, `online`, `poll`, `search_menu`, `signin`, `social`, `tagcloud`.
  Changed upstream in this range (not taken): `alt_auth`, `banner`, `blogcalendar_menu`, `faqs`, `gallery`, `import`,
  `list_new`, `newsfeed`, `newsletter`, `online`, `social`, `tagcloud`.

---

## Markers

Counted with `git grep` over the tracked `*.php`, `*.js`, `*.css` files (combined) and `*.xml` (separately), lines.

| Marker | before (php/js/css) | before (xml) | after (php/js/css) | after (xml) |
|---|---|---|---|---|
| `LITE MODIFICATION` | 47 | 1 | 47 | 1 |
| `LITE FEATURE` | 3 | 0 | 3 | 0 |
| `LITE-SKIP` | 86 | 0 | 86 | 0 |

`upstream PR #N (pending merge)` markers: #6895 — 1 before, 1 after (kept, still open).

- Removed: none. Added: none. No difference against step 1.5.

## Checks

- `php -l` (PHP 8.3.6) on all added/modified PHP files of the branch (`git diff --name-only --diff-filter=AM
  main..HEAD -- '*.php'`): no errors. Done per directory before each commit as well.
- `git diff --name-only main..HEAD`: `elanguages/` (8), `ehandlers/` (61), `eadmin/` (25), `eweb/` (1), root (9:
  `class2.php`, `comment.php`, `cron.php`, `fpw.php`, `page.php`, `signup.php`, `user.php`, `userposts.php`,
  `usersettings.php`), `ecore/` (15), `eplugins/` (89) — plus the two `audit/` files. Nothing outside the eight scopes.
- `git status` clean, no `.rej` / `.orig`.
- Branch `sync-upstream-2026-12-10` pushed; `audits-not-delete-me` updated with this report and the registry and
  pushed. No merge, no PR, nothing pushed to `main`.

---

## install.php: upstream fixes ported

Added after round 7 on the same branch and the same baseline (`8e098c9c3`). HEAD before: `5645b5684`. All four
upstream commits are ancestors of `8e098c9c3` (`git merge-base --is-ancestor`). Only their `install.php` change was
taken (`git show <sha> -- install.php`); the `e107_tests/` parts were dropped. Each patch applied cleanly with
`git apply --3way`, in the order below. No hunk touched code under a Lite marker or code Lite changed on purpose; no
path literal needed mapping. No marker added (`install.php` is a Lite-owned file).

| # | Upstream | Lite commit | What changed (Lite `install.php`, line after the port) |
|---|---|---|---|
| 1 | `d13da6e4d` fix(install): encode the site name the preferences step shows again | `dfe6f41c8` | `stage_6()` `:1725` — the re-shown `sitename` goes through `$tp->toAttribute($_POST['sitename'], true)`. `$tp = e107::getParser()` is set at the top of `stage_6()`; `e_parse::toAttribute()` exists (`ehandlers/e_parse_class.php:3498`). |
| 2 | `04afcece4` fix(install): encode the email address the administrator step shows again | `6e501a482` | `stage_5()` `:1594` — the re-shown admin email goes through `self::asText()`. New `private static function asText($text)` `:1623` (`htmlspecialchars($text, ENT_QUOTES, 'UTF-8', false)`) in `e_install`; placed as upstream places it, between the docblock of `stage_6()` and the method (same as upstream). |
| 3 | `f94163acf` fix(install): show the database server's messages as text | `a59a0b66f` | `self::asText()` around the DB error texts and the server note: `stage_3()` `:1242`, `:1286`, `:1311`; `stage_4()` `:1487` (`$mysql_note`); `create_tables()` `:2745`, `:2755`, `:2793`. All in class `e_install`; `getLastErrorText()` is in `ehandlers/Database/ConnectionTrait.php:1108` (identical to upstream). |
| 4 | `0d7cbd2ed` fix(install): take the installer's language only from its own list | `93b98e09a` | `stage_2()` `:1017–1021` — no longer copies `$_POST['language']` (the `get_lan_file()` path still does, then settles it). `import_configuration()` `:2187` — calls `settleLanguage()` and logs a warning when the language was replaced. `get_lan_file()` `:2536` — `settleLanguage()` instead of the bare English default. New `private function settleLanguage()` `:2559`: keeps `previous_steps['language']` only when `get_languages()` lists it, else `English`. `get_languages()`, `get_lan_file()`, `stage_2()`, `settleLanguage()` are now line-for-line equal to upstream; `get_languages()` reads `e107_dirs['LANGUAGES_DIRECTORY']`, so it lists `elanguages/` in Lite. |

| 5 | `14c993f9f` fix(install): resume from the cookie on a page load only | `be058a6bf` | top level, `:418` — the `e107install_state` cookie stands in for `$_POST['previous_steps']` only when `$_SERVER['REQUEST_METHOD']` is `GET`; the three comment lines above the condition are removed, as upstream. Lite had the same cookie fallback (identical block; the cookie is set at `:372`, cleared at `:394–396`, and its value is still checked by `install_state_verify()` below); `14c993f9f` is an ancestor of `8e098c9c3`. `varset()` is loaded at `:281` (`core_functions.php`). Ported after the other four, by a separate instruction. |
`import_configuration()` still differs from upstream only by the round 6 not-taken `2f3dc809b` (`nologs` position).

Line numbers in rows 1–4 are as after commit 4; commit 5 removes three comment lines at `:418`, so in the final file
every line from `:418` on is three lower (e.g. `asText()` `:1620`, `settleLanguage()` `:2556`).

**STOPs:** none.

**Markers in `install.php`:** before 5, after 5 (the same five marker lines; now at `:67`, `:1682`, `:2024`, `:2059`, `:3132`,
before at `:67`, `:1677`, `:2019`, `:2054`, `:3108`). After the cookie fix (commit 5): 5, at `:67`, `:1679`,
`:2021`, `:2056`, `:3129`. No change.

**Updated rule:** Lite keeps its own `install.php`, but upstream security fixes in it are reported and ported one by
one, each as its own commit `install: port upstream <short-sha>`.

**Checks:** `php -l install.php` clean after each commit. The five commits change only `install.php`; this report
change is the only other file. `git status` clean, no `.rej` / `.orig`. Both branches pushed; no merge, no PR,
nothing to `main`.
