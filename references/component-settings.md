# Component settings overrides

`skeeks\cms\base\Component` stores configurable settings in
`cms_component_settings` at three levels: default (`cms_site_id` and `user_id`
empty), site and user. At runtime the effective value is merged along the
component's `overridePath`, by default `default → site → user`; a later level
wins for every key it contains, even when it holds only one attribute.

## Which record administration edits

`AdminComponentSettingsController::actionIndex()` decides the level from the
current site:

- the default site (`cms_site.is_default = 1`) reads and saves only the
  default record (`overridePath = [default]`);
- any other site reads `default → site` and saves its site record.

`actionSite()` (`/admin-component-settings/site?site_id=N`) explicitly edits a
site record, including the default site's one. The ordinary settings page of a
default site therefore never shows a site-level record, while that record still
overrides the page's values on the storefront.

## Contract for programmatic writers

Every writer outside administration — MCP/REST tools, migrations, console
commands, installers — must save to the same level administration uses for that
site: `OVERRIDE_DEFAULT` on the default site, `OVERRIDE_SITE` elsewhere. Do not
create a site-level record for the default site as a side effect of a partial
update: the user will edit the visible default page and the change will
silently have no effect for the keys in that record.

Save a partial update with `save(true, $attributeNames)`; `Component::save()`
merges those keys into the existing record value instead of replacing it.
Restore the shared component's `overridePath` after writing, because
`Yii::$app->get()` returns the application singleton.

When a site-level record already exists on the default site and contains a key
being written to the default record, report it: the stored default is shadowed
until that site-level key is removed. There are no delete tools in
`skeeks/cms-mcp`; removal is done through administration (settings removal,
`do=sites`) or by an explicitly authorized database operation, followed by
cache invalidation of the component.

`skeeks/cms-mcp` `cms_component_settings_update` implements this contract and
returns `override` and optional `warnings` in its response.

## Reading settings outside the current request site

Verified 2026-10-21 with `skeeks/cms-communication` `MailFileSettings` in a
console/queue context: `new SomeSettings()` or
`new SomeSettings(['cmsSite' => $site])` returned only the class defaults even
though a stored default record existed. Readers in jobs, consoles or for
another site set the site and call `refresh()`, as `AdminComponentSettingsController`
does: `$s = new SomeSettings(); $s->cmsSite = $site; $s->refresh();`
(reference: `MailFilePolicy::siteValues()`). Cache per site within one run
and reset the cache after saving.

## Instances outside the application component

The settings page (`AdminComponentSettingsController::actionIndex()`) builds
the component with `new $componentClassName()`, not through
`Yii::$app->get()`. Properties that only the application configuration sets
(secrets, keys from `$params`, injected services) are therefore empty on that
page. A component that needs them while validating or rendering its form
resolves them in `init()` from the application's component definition without
instantiating it: `Yii::$app->getComponents(true)[<id>]` is the definition
array, or the object once it is created. `skeeks/cms-ceramic3d`
`Ceramic3dComponent::inheritSecrets()` (verified 2026-12-17 on the stand: the
page showed «ключ шифрования не задан» before, the working key state after).

A write-only virtual attribute of a settings form (a password field whose
getter returns '') needs `'skipOnEmpty' => false` on its inline validator,
otherwise the validator never runs; a partial `save(true, $names)` must list
the virtual attribute in `$names` so that it is validated, while only public
properties are stored.

## Own settings page with dynamic reload

A settings form rendered on a full admin page (not in a panel iframe) must get
its own form id. `Component::beginConfigForm()` leaves the default `w0`, and the
work timer form in the admin header is also `w0`; the dynamic reload of a field
(`RequestResponse::DYNAMIC_RELOAD_FIELD_ELEMENT`) posts the first `#w0` on the
page — it toggles the timer instead of reloading the settings. Override
`beginConfigForm()` with an explicit `'id'` (see `cms-communication`
`MailFileSettings`).
