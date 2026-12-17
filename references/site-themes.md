# Site themes: the active theme, per-theme settings, minimal assets

Verified 2026-12-16 against `skeeks/cms` (`models\CmsTheme`, `web\View`,
`controllers\AdminCmsThemeController`), `skeeks/cms-mcp`
(`CmsSiteService::themeActivate`, `tests/theme-activate.php`) and
`skeeks/cms-theme-unify-v2` (`assets\UnifyThemeAsset`, `assets\UnifyMinAsset`).

## One active theme per site

- A site's themes are rows of `cms_theme` (one per configured code of
  `view->themes`, optionally limited by `site_ids`). The public site renders
  the row with `is_active = 1`; inactive rows hold `NULL`, not `0`.
- The database keeps one active row per site: unique index
  `cms_theme__is_active_uniq` on (`cms_site_id`, `is_active`). Never write
  `is_active = 0`, and never set a second row active before clearing the old
  one.
- Change the active theme only through `CmsTheme::activate($copyConfig,
  $dryRun)`: it refuses a code that is not configured for the row's site
  (`isAvailableForSite()`), clears the other rows and saves this one in one
  transaction, and its `save()` invalidates the table cache tag that
  `View::init()` uses to pick the theme. A raw `updateAll` does not
  invalidate that cache.
- `CmsTheme::findActiveForSite($siteId)` reads the active row.

## Settings belong to a theme

`cms_theme.config` is stored per row and validated by the theme's
`configFormModel` (its `safeAttributes()` are the accepted keys). Switching
the theme does not move settings such as `header_custom_html`,
`footer_custom_html` or `css_code`. `activate()` copies them only on request:
`true` copies every saved key of the previous active theme that the new form
accepts, a list copies only those keys; values are validated by the new form
and an invalid value aborts the whole switch. The result reports `copied`
keys and `skipped` keys with `not_set` / `not_supported`.

## API

`cms_theme_activate` (cms-mcp) is the only API path to switch the theme:
administrator role, `cms.theme.write`, preview without `confirm=true`
(`requires_confirmation`), result with the previous, target and active theme.
`cms_theme_update` changes settings only and refuses `is_active`.

## Unify minimal assets (`is_min_assets`)

`UnifyThemeAsset` swaps `UnifyDefaultAsset` for `UnifyMinAsset` when the theme
setting `is_min_assets` is on; both Unify and Unify shop themes go through it.
By the owner's decision the minimal set deliberately does not load the fancybox
gallery (`UnifyHsPopupAsset` / `cms\assets\FancyboxAssets`), neither eagerly
nor on demand. A site in this mode that keeps `data-fancybox` or
`js-fancybox*` markup handles those links with its own script (the site's
shared JS); a page that needs fancybox registers the asset itself. Do not add
the gallery or a loader for it to `UnifyMinAsset`.

## Package templates for element and section pages

`ContentElementController::actionView()` renders `cms_content.view_file` (or
the content code) and `TreeController` the section's `view_file` (or its type);
`ViewNameValidator` accepts only names inside the application view namespace,
so a package cannot point them at its own alias. `skeeks\cms\base\Controller`
resolves such a name through every path of `theme->pathMap['@app/views']`
(`<path>/modules/<module>/<controller>/<name>.php`) and then the controller's
own view path. A package ships default templates by appending its directory to
the end of `pathMap['@app/views']` on `Application::EVENT_BEFORE_ACTION`
(after the theme is chosen); any theme path earlier in the list overrides the
file with the same name. Verified 2026-12-17 with `skeeks/cms-ceramic3d`
`Bootstrap::addThemeViews()` (content code `ceramic3d-project`, section view
`ceramic3d-projects`) on the local skeeks.com stand.

A theme that only adds something around an include of a parent theme (a block
before the stock `_product-bottom-info` of the shop card) keeps a file with the
same name and renders the original by its alias. In Yii 2.0.55 a view is
included inside a closure (`View::renderPhpFile()`), so there is no
`$_params_` in it: take the parameters with `get_defined_vars()` on the first
line, before declaring own variables, and pass them on —
`$this->render('@skeeks/cms/themes/unifyshop/views/.../_product-bottom-info', $params)`.
Verified 2026-12-17 on yar-plitka.ru (`$_params_` gave «Undefined variable»
and 500 on every product card).
