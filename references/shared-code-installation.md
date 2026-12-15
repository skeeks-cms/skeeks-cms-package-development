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

- cms-shop `CouponController::actionView()`: `RuntimeAsset` has
  `sourcePath = '@runtime'`, so the whole runtime folder of the site (logs,
  temporary uploads) is published into the public assets folder. This affects
  ordinary sites too.
- cms-shop `ToolsController` creates mPDF without `tempDir` (writes to
  `vendor/mpdf/mpdf/tmp`); `AdminCmsTaskController` passes `@runtime/mpdf` —
  follow that.
- cms `AdminInfoController` writes `ROOT_DIR/global.php`;
  `AdminToolsController::actionViewFileEdit()` rewrites any writable file by
  an absolute path from the request.
- `ExportTask.file_path` and the CSV import path are joined to an alias
  without normalization (`/../`).

New code: take paths from `@runtime` or a documented property, never from
`@webroot`, `@app`, `@frontend`, `ROOT_DIR` or a vendor folder.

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

## Copying a database without external programs

The template "Магазин" has no views, triggers, routines or generated columns,
so a copy by queries is exact: `SHOW CREATE TABLE` (it carries foreign keys
and the auto-increment value; `CREATE TABLE … LIKE` drops foreign keys) with
`FOREIGN_KEY_CHECKS = 0`, then `INSERT … SELECT`. 232 tables take about 9
seconds on the stand; check for those four kinds of objects before relying on
it. Database names used in grants must not contain `_` (a wildcard in MariaDB
privileges).
