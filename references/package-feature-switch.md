# A package feature switched on by project params

A package installed by `composer require` must leave a site working as before until the project
gives it its values. Verified with `skeeks/cms-ai-service` 1.0 (`AiAccess`, `src/config/common.php`,
tests `disabled-site.php` and `access-stand.php`).

## Values come from the params group

Project values (addresses, lists, catalogs) live in the project's params group
(`config/common/params.php` or an environment file of `configuration.php`), not under `params` of
the application config: package config files see them as `$params` while the merge plan is built.
Yii Config never copies `$params` into `Yii::$app->params`, so the package config maps its own key
explicitly — otherwise runtime code sees nothing (verified: `cmsAi` was absent from
`Yii::$app->params` until mapped):

```php
'params' => ['cmsAi' => $params['cmsAi'] ?? []],
```

Secrets stay out of params: a file path or an environment variable
([external-service-secrets.md](external-service-secrets.md)).

## Off means absent

- One class answers "configured" (all required values present) and "allowed" (configured, signed
  in, has the package permission). Every entry point checks it before CSRF and before reading data:
  off — 404, guest or no permission — 403, a record of another owner — 404.
- Register job types and their queue lanes in the package config only when the deciding param is
  set (`if (… $params['cmsAi']['executorUrl'] …)`): a registered lane gets a worker or dispatcher
  channel on hosting even when nothing is ever queued.
- UI hooks (header actions, card blocks, URL rules) are attached in the bootstrap only when
  configured, and render only when allowed.
- REST/MCP tools: the provider returns `[]` while off, and `components.cmsMcp.toolPermissions`
  maps each tool name to the package permission (otherwise every employee with
  `cms.admin-access` and the OAuth scope may call it).

## Rights from configuration

Declare permissions in `components.authManager.config` of the package config; `rbac/init` creates
them, adds them as children of the roles listed (give them to `CmsManager::ROLE_ADMIN` only) and
gives every permission to `root`. Permissions per configured item (one per engine profile) can be
generated from `$params` by a static method; adding an item then needs `rbac/init` again. A
permission that does not exist is denied to everyone, so a missing `rbac/init` fails closed.

## Testing a site without the params

Boot the site's real config with the base params group instead of the environment one —
`new Config($paths, null, [RecursiveMerge::groups('web', 'web-' . ENV, 'params', 'params-web-' . ENV)], 'params')` —
so package configs are built without the environment file that holds the feature's params. Also
`require` the package config file with `$params = []` and with values, and compare. Event handlers
attached at class level by the bootstrap are in the private static `yii\base\Event::$_events`
(read through `ReflectionProperty`); filter them by the closure scope class, other packages attach
their own.
