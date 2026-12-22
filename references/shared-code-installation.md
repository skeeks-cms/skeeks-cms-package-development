# One code directory for many sites (shared installation)

Verified 15.12.2026 with `skeeks/cms-quick-sites` on a stand (SkeekS CMS
6.4.9.95, the base project "Магазин"): one code directory and vendor, a
separate database and folder per site. The package owns its own design
(`ARCHITECTURE.md` there); this file keeps only what any package author must
know so that a package stays usable on such an installation.

## Choosing the site before the application

`skeeks/cms/global.php` requires `ROOT_DIR/global.php` before Composer
autoload and before the Yii Config merge. That file is the only hook early
enough to pick a database per request: it must not rely on autoload or Yii.
The project layer of the merge plan (`config/common/main.php`,
`config/common/params.php`) is evaluated at run time on every request, so it
may return per-site values; `params['db']` and
`params['request']['cookieValidationKey']` are what the base project reads.

Console commands started by the application (`php yii …` from `ROOT_DIR`:
cms-agent, cms-job consumers, cms-rbac) inherit the environment. A site chosen
by an environment variable therefore reaches child processes of the console
(verified with cms-agent and cms-job). A web request has no such variable
unless the hook sets it with `putenv()`.

## Where packages write files

A package must write only under `@runtime`, the storage cluster or a path it
exposes as a setting. These places do not follow that rule and are redirected
by configuration on a shared installation:

| Writes to | Who | Redirect |
|---|---|---|
| `@webroot` + request path | image previews (`ImagePreviewController`, imaging filters), `StorageFileController` links, `ogImage` (`@webroot/uploads/og`), `cms-export*` handlers, Unify theme css (`@webroot/assets/unify`), `robots.txt` read by cms-seo | a per-site web root: `components.request.scriptFile` (plus `scriptUrl`, `baseUrl`) in web, the `@webroot` and `@web` aliases in console |
| `@app/runtime` | the temporary directory of `skeeks\sx\Dir` (`@app/runtime/tmp-skeeks`, every storage upload), `AssetBundle` js glue | alias `@app/runtime` |
| `@frontend/runtime`, `@console/runtime` | `cms.tmpFolderScheme` (cache cleaning), console `ajaxfileupload.private_tmp_dir` | aliases with the same names |
| `@root/frontend/web` | `SitemapGenerator::$webroot` | container definition of the class |
| `ROOT_DIR/backup/db` | `dbDumper.backupDirPath` | the component property (absolute path) |
| `@root/console/runtime/cms-jobs/…` | `jobWorkspaces`, `jobLogs`, `jobDispatcher.lockPath`, `WorkerController::$cronLockPath` | their properties |

Yii resolves the longest registered alias, so `@app/runtime` can be pointed
elsewhere while `@app` stays the code directory. `assetManager.basePath` must
then be set explicitly to the shared `frontend/web/assets`: it defaults to
`@webroot/assets`, and `LocalFonts` requires that folder inside `@root`.

Not redirectable by configuration (a package change is needed):

- cms `AdminInfoController` writes `ROOT_DIR/global.php`;
  `AdminToolsController::actionViewFileEdit()` rewrites any writable file by
  an absolute path from the request.

New code: take paths from `@runtime` or a documented property, never from
`@webroot`, `@app`, `@frontend`, `ROOT_DIR` or a vendor folder.

Rules that follow from the places already corrected:

- Never publish `@runtime` or a part of it as an asset bundle: with
  `linkAssets` the public folder becomes a link to the live runtime (logs,
  cache, temporary uploads). A generated file a visitor must get is sent by a
  controller action from `@runtime/<own folder>` (cms-shop
  `CouponController::actionImage()` — the coupon picture for `og:image`).
- mPDF always gets `tempDir` under `@runtime/mpdf` (the `pdf` component of
  kartik does it itself; a direct `new \Mpdf\Mpdf()` must pass it — cms-shop
  `ToolsController::mpdfTempDir()`, cms `AdminCmsTaskController`).
- A file path typed in a task or a form is never joined to an alias as is.
  Export: `skeeks\cms\export\helpers\ExportPath::error()` /`resolve()` —
  one leading `/`, no `..`, hidden names or back slashes, a data extension
  only (never a script); `ExportHandler::getRootFilePath()` throws
  `InvalidConfigException` for anything else, so every handler that writes by
  `rootFilePath` is covered, and a folder for generated parts is checked with
  `$isDirectory = true` (cms-export-sitemap `rootSitemapsDir`). Import:
  `ImportCsvHandler::filePathError()` — a file of the site inside the web root
  with a csv/txt/tsv extension, or an http/https address that is not this
  server or a private network (`ImportCsvHandler::$allowPrivateSourceHosts`
  for a stand, set by code); redirects of the remote server are not checked.
  With the 2026-12-16 changes, resolve the trusted base alias separately.
  Local import checks each segment on every lookup, without caching a previous
  local path. For export validation pass the base as the third argument of
  `ExportPath::error()`; without it the check covers syntax only. At use time
  `resolve()` checks every segment below the base, including missing targets
  of symbolic links. Resolve generated sitemap parts too, not just their
  directory. These checks assume no concurrent replacement during file I/O.

## Templates selected from settings

Use `skeeks\cms\validators\ViewNameValidator` on model fields and call
`ViewNameValidator::forRender()` on the final choice before rendering, even
for old records and fallback codes. Empty model values select the existing
default. Nonempty names consist of letters, numbers, underscores and hyphens
in slash-separated segments. Only the optional exact prefix `@app/views/`
(Unify widgets) and optional suffix `.php` are supported. The guard adds
the suffix if omitted and throws `InvalidConfigException` on invalid names.
It does not test existence. Yii still resolves the view through the trusted
controller/widget views and theme map. Keep those directories read-only to
the site and do not map or link them to writable locations.

Verified in Tree (including CmsTree), CmsTreeType, CmsContent, TreeController,
SavedFilterController, ContentElementController and WidgetRenderable::run().
A widget overriding run() without calling its parent must guard its own
render call. cms-mcp's cms_tree_create/update use model save(), and
cms_tree_validate uses validate().

## Widgets in page text

`[sx]w=form&form_id=N[/sx]` is searched in the finished HTML of every view
outside the backend, because site themes and editor fields both contain it.
That HTML also carries visitor input, so the markup is untrusted by contract
(`skeeks\cms\helpers\TextWidgetMarkup`, verified 2026-12-22):

- Only widgets listed in `Skeeks::$textWidgets` run: by short code or by the
  full class name of old records (`-` for `\`). The package lists only the
  form widget. Anything else stays on the page as text.
- Only listed parameters pass, as strings matching their regular expression;
  others are dropped silently. Never list scripts, HTML, options arrays, paths
  or object settings. The view name for markup has no slashes or aliases.
- Marks inside attributes, `script`, `style`, `title`, `textarea` and comments
  are not run.
- A project adds a widget in its configuration:
  `components.skeeks.textWidgets['code'] = ['class' => …, 'params' =>
  ['name' => '~\A…\z~']]`. List it only if any visitor may see it with any
  accepted value: a visitor can still place a listed widget in text that shows
  their own input.
- Without `namespace` the stored settings key is `md5` of the decoded mark;
  keep it, or saved block settings are lost.

## Closing an API tool or an admin section by configuration

- REST/MCP: `components.cmsMcp.toolPermissions[<tool name>]` replaces the
  permission of one tool. A permission name that does not exist is denied to
  everyone, `root` included (`CmsManager::checkAccessRecursive()` returns
  false for an unknown item): the tool leaves the catalog and a call answers
  403 (REST) or a protocol error (MCP). No change of cms-mcp is needed.
- Admin: a handler of `Application::EVENT_BEFORE_ACTION` that matches
  `Action::getUniqueId()` (`cms/admin-info/php`,
  `cmsAgent/admin-cms-agent/index`) against patterns and throws
  `ForbiddenHttpException` closes a section for every role.

## Creating a user and signing in within one request

`CmsUser::setEmail()` keeps the address pending; it is written in the
after-save handler. `user->login()` saves the same object again (login marks)
and the pending address is inserted a second time ("Email не добавлен …
уже существует"). After saving a new user, load it again
(`CmsUser::findOne($id)`) before `login()`.

An administration user also needs `email`, `first_name`, `last_name` (the
admin does not let past the profile without them) and a fresh
`last_admin_activity_at` (otherwise the admin asks for the password at once).

## Writing site domains by queries

`cms_site_domain` has a unique key on (`cms_site_id`, `is_main`): only the main
domain has `is_main = 1`, every other domain of the site has `NULL`, not 0. A
second alias written with 0 fails with a duplicate key. Verified 2026-12-16
(`cms-quick-sites` `Sites::setDomains`).

## Certificates on a shared code installation

When one web server serves every site, pick the certificate by SNI with
generated `server` blocks (one per certificate, `server_name` = its names) and
let the default 443 server carry the common certificate: a domain without its
own certificate then gets the common one (a browser warning for that domain
only), and the configuration never points at a missing file. Write the
generated file only through one routine: new text, the web server's
configuration test, the previous text back on failure, reload only after a
passing test. Derive "this domain works over HTTPS" from one rule — a valid
certificate covers the name — for the site's domain flag (the application builds
its own redirects from it) and for the web server's HTTP→HTTPS redirect alike;
never let a caller set the flag independently: a redirect in the web server
plus an HTTP flag in the site is an endless redirect loop (seen in production
2026-12-16). Keep a sweep that compares the flags and the generated file with
the certificates and repairs them, run after issue and renewal and on a
schedule so an expired certificate drops HTTPS. Verified 2026-12-16 (`cms-quick-sites`, `Nginx` and
`Certificates`, `ARCHITECTURE.md` «Сертификаты»).

## The shared base domain is not a site

When sites live on subdomains of one base domain that is not a public suffix,
the base domain itself is one browser "site" with all of them. Never run the
application, a session, a login or owner-editable content on it. Answer the
base domain from the early hook, before the registry and the application: a
static file supplied by the installation project (the package gives the
mechanism, the project gives the page), no cookies, and a
`Content-Security-Policy` that forbids scripts whatever the file contains;
every other path of the base domain is the ordinary "no such site" 404. With
the page present the base domain cannot be a site even if the registry has
such a row. Verified 2026-12-16 (`cms-quick-sites`,
`SiteResolver::platform()`, `ARCHITECTURE.md` «Страница домена платформы и
свои страницы ответов»).

## Copying a database without external programs

The template "Магазин" has no views, triggers, routines or generated columns,
so a copy by queries is exact: `SHOW CREATE TABLE` (it carries foreign keys
and the auto-increment value; `CREATE TABLE … LIKE` drops foreign keys) with
`FOREIGN_KEY_CHECKS = 0`, then `INSERT … SELECT`. 232 tables take about 9
seconds on the stand; check for those four kinds of objects before relying on
it. Database names used in grants must not contain `_` (a wildcard in MariaDB
privileges).

## Files copied to a server keep LF

A package that ships files copied to a server as they are (cron samples, web
server configs, hooks, shell scripts, a project template) pins them to LF in
`.gitattributes` (`* text=auto eol=lf`), and its acceptance scenario refuses a
carriage return in them. On a Windows checkout with `core.autocrlf` both the
working copy and `git archive` give CRLF. cron ignores a whole `/etc/cron.d`
file with CRLF (`bad minute … this crontab file will be ignored` in syslog)
and reports nothing else: on 2026-12-16 the platform schedule did not run for
ten hours while the sites answered. After installing a cron file, read syslog
for `RELOAD` without `ERROR`. Verified in `cms-quick-sites` 1.1.0.

## An API key issued by the platform, without the owner's browser

A server agent that works on one site without a person gets its key from the
platform, not from the OAuth pages of the site. Verified 2026-12-18 against
`cms-oauth2-server` 1.0.2 and `cms-mcp` 1.0.31, neither changed
(`cms-quick-sites` `AgentKeys`, `ARCHITECTURE.md` «Ключ агента»):

- A key is a row of `cms_oauth_access_token` in the site database:
  `token_hash` = sha256 of the key, `scopes` (JSON list), `expires_at`,
  `revoked_at`, `client_id` and `cms_user_id` (both required, foreign keys).
  Only the hash is stored, so a copy of the database does not reveal the key.
- `Oauth2ServerComponent::validateAccessToken()` checks the hash, `revoked_at`,
  `expires_at`, that the user exists, and the resource. It does not look at the
  client (`is_active`) or at the user's `is_active`. Setting `revoked_at`
  revokes at once; there is no cache.
- An empty `resource` is accepted by both REST and MCP on any domain of the
  site. A key bound to `<host>/cms/rest-api` answers 403 on `/cms/mcp` and the
  reverse; the URI is absolute, so it also binds the key to that host and scheme.
- Give every such key its own client with `is_active = 0`, a secret hash that
  never verifies and no redirect URIs: the OAuth endpoints then give it no
  code, no exchange and no refresh. The client name is what the API log and
  `McpComponent::getCurrentClientName()` show, so it carries the run label.
  Use a `client_id` prefix the site never generates (its own are `oauth_…`).
- The key acts as a site user. Every tool needs `cms.admin-access`
  (`McpComponent::$permissionName`): roles `editor`, `manager`, `worker`,
  `admin`, `root` have it. A dedicated user with the single role `editor`, no
  email or phone and a random password keeps the agent's records apart from
  the owner's (`created_by`) and cannot sign in. `cms_theme_activate` and the
  `cms_content_property_*` writes additionally require the administrator role.
  Roles are in `auth_assignment` (`item_name`, `cms_user_id`); clear the site
  cache after changing them by queries.
- Scopes are the only filter of the tool list, so the allowed scopes are a
  closed list in the issuing code, never an argument, and the acceptance test
  pins the resulting tool names: a package update that adds a tool to an
  allowed scope must fail the test until the tool is reviewed.
- The key gives no session (`setIdentity()` without login), and
  `cms/oauth/authorize` requires a signed-in user, so a key cannot mint keys.

Open on the same check: `cms/oauth/register` creates a client for anyone, and
`cms/oauth/authorize` gives a signed-in user's code to that client without a
consent screen (a link sent to the owner is enough for a 30-day key with any
scopes). A shared installation closes both routes for every role with the
before-action handler above when owners are not meant to connect their own
clients. `cms_storage_file_upload` of `cms-mcp` 1.0.31 and older leaves base64
and `source_url` files with mode 0600 (`tempnam()`), served only when the web
server runs as the PHP user; newer ones give them `0666 & ~umask()`, as
`move_uploaded_file()` does. Do the same wherever a `tempnam()` file is moved
into the public storage.

A caller that works through the technical address of a site needs a key without
a resource (`both`): one bound to REST carries the main domain and is refused
with 403 elsewhere. Pages of the technical address redirect to the main domain
(`cms-seo` CanUrl); `X-Skeeks-Site-Preview` on GET keeps the page there
(`QuickSite::previewHere()` sets host, scheme and port of `canUrl` before the
action). Limits of the web PHP are not those of the CLI: let the web process
write them down and let the check read the file (`web_request_size`).

### Widget templates chosen by code

`WidgetRenderable::run()` applies the rule by the origin of `viewFile`:

- mass assignment (`setAttributes()`: stored component settings, settings
  form, API) and `[sx]...[/sx]` page markup (`Skeeks::textWidget()`) use
  `forRender()`: a name or `@app/views/...` only;
- widget configuration in PHP and a direct `$widget->viewFile = ...` use
  `forCode()`: additionally another alias with a path, for example
  `@skeeks/cms/search/views/result/_widget` or `@template/widgets/...`.
  `..`, dots in names, absolute paths and other extensions are refused.
  `@app/...` keeps the settings rule because themes append setting values to it.

A stored value equal to the value set by code stays trusted. The settings form
still refuses any other alias, so a widget with a package template cannot save
its form with that value prefilled.

Do not treat widget configuration built from data as code: text, request or
database parameters must go through `setAttributes()` or be checked with
`ViewNameValidator::isSettingsName()` first. Do not use `callAttributes` as
proof of origin: it also contains values assigned from markup.

Contract test: `skeeks/cms` `tests/widget-code-view.php`.
