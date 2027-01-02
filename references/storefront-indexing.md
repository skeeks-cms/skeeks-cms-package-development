# Storefront indexing: canonical, empty listings and sitemap

## Canonical

`skeeks/cms-seo` `CanUrl` adds `<link rel="canonical">` at the end of the page
only for controllers listed in `CmsSeoComponent::$canUrlEnableDefaultControllers`
and only when a page did not set its own canonical. The list includes
`cms/tree`, `cms/content-element`, `cms/saved-filter`, `cms/cms`,
`shop/brand` and `shop/collection`. A project can switch the mechanism off
with `'seo' => ['canUrl' => false]`; check the project config before
concluding that canonical is broken in a package.

`TreeController` sets an explicit canonical from `Tree::canonicalUrl`. A tree
with `redirect_tree_id` has the redirect target as its URL, so its canonical
points there as well.

### Query params of a listing

On these controllers `CanUrl` 301-redirects every query param that was not
declared to the clean address, so an undeclared `?page=` or filter param
silently opens the first unfiltered page. Declaration happens in two ways:

- `ListView`/`GridView`: `CmsSeoComponent::_addCanurlParams` runs on
  `EVENT_AFTER_RUN` and declares the pagination page and page-size params.
  A listing that renders items in its own loop with a bare `LinkPager` gets
  no declaration — render package listings through `ListView` with the shared
  `skeeks\cms\backend\widgets\BackendScrollAndSpPager` («Показать ещё» plus
  page numbers, as product lists; set `container`/`item` selectors of the
  grid and card).
- Own filter params: `\Yii::$app->seo->canUrl->ADDimportant_pname('<param>')`
  (kept in canonical) or `ADDminor_pname()` (allowed, dropped from canonical)
  in the template before output; check `isset(\Yii::$app->seo)` and
  `->canUrl` since a project may switch canonical off.

Verified on `skeeks/cms-ceramic3d` «Готовые проекты» (`?room=`, `?page=`).

A part of the page that comes by a second request (filters by `PjaxLazyLoad`) declares its params too late: the first request has already redirected a visitor who opened
an address with a filter. Whoever builds the first answer declares them: `CollectionPage::catalog()` of `theme-unify-shop` names `f` itself. Check by opening the
address directly, not by clicking the filter.

## Empty listings

The listing itself decides emptiness: `theme-unify-shop`
`views/modules/cms/tree/catalog.php` (sections and saved filters) and
`views/modules/shop/brand/view.php` register meta robots `noindex, follow`
when the counted listing total is zero. Do not detect emptiness by the
«Товары не найдены!» text: several templates render an empty listing without
it.

The default listing hides out-of-stock products according to
`ShopSite::is_show_product_only_quantity`, applied by
`AvailabilityFiltersHandler`: `0` — no stock filter, `1` — stock in the
site's stores, `2` — stock in the site's and supplier stores (for the product
or its offers). A brand or filter with products can therefore be empty.

Collection pickers outside a listing apply the same rule without the session:
`cms-shop` `BrandController::actionCollections` (the theme brand-line popup)
keeps only collections whose `id` is in a subquery of active site elements
joined through `shopProduct.collections` and passed to
`ShopComponent::filterByQuantityQuery`; with mode `0` the list is unchanged.
Reset the subquery's `groupBy` and select distinct `collections.id`.

## Sitemap

`cms-seo` `SitemapGenerator` is shared by the native job
`seo.sitemap.generate` (`SitemapJobHandler`) and the CLI command
`seo/sitemap/generate`; production sites run it as the job
(`cms-job/worker/push seo.sitemap.generate`). It runs without a web session,
so it must not use `AvailabilityFiltersHandler`, which reads the session.

Brands are excluded when the brand has no products visible in the default
listing: active site elements without child offers, with the stock rule above.
Saved filters using the `catalog` view check their own category query, including
descendants and optional secondary bindings, plus the saved brand, country and
property selector. A brand's stock elsewhere must not populate an empty category
selection. Property selectors use the storefront EAV `property_id` + `value_enum`
predicate and accept a match on the product or its child content element
(`parent_content_element_id`, not `main_cce_id`). Apply the same default stock
rule to the selected parent product. Unknown selectors and custom views are
retained conservatively; a single matching visible product is sufficient.

The generator excludes inactive trees and saved filters whose parent is inactive
or explicitly non-indexable. For the `catalog` view, it checks active site
products across descendants and optional secondary bindings, excludes child
offers, and applies the same default stock rule. Other tree views are retained.
Console execution reads `is_join_second_trees` from the active `CmsTheme.config`
(PHP serialization, not JSON); `includeSecondaryTreeProducts` can explicitly
override it when project theme defaults differ from the stored settings.
Collections require an active collection and an active site product linked
through `shop_product2collection`. Their listing does not apply the catalog's
stock/offer exclusions, so the generator must not apply those exclusions either.

Published sitemap parts are persistent public output, not a JobContext temporary
workspace. Build complete XML in a locked staging directory, replace each part
at its stable public address, then publish the index last. This gives complete
individual XML responses, not an atomic snapshot across separate HTTP requests.
When a group/part disappears, retain its stable address with an empty urlset;
exclude it from the new index. This avoids cached-index 404s without keeping
obsolete page URLs or accumulating one public directory per run. Static XML
cache headers and migration of old versioned addresses belong to the web server;
the owning `cms-seo/SITEMAP.md` documents the publication and rollout contract.
## 404 page

`cms` routes errors to `cms/error/error`; `base\Controller::render` resolves
the view through the theme, so `theme-unify-shop`
`views/modules/cms/error/error.php` overrides the core
`@skeeks/cms/views/error/error` for shops. For 404 it renders navigation:
`ShopSite::catalogMainCmsTree` and its active children (without free-link
`redirect` sections), falling back to active level-1 sections when a site has
no catalog, plus a `contacts`/`kontakty` level-1 section and the site phone.
It keeps HTTP 404, registers meta robots `noindex, follow`, gets no canonical
(`cms/error` is not in the CanUrl list) and never redirects. Navigation
lookups are wrapped in `try/catch` so the error page cannot fail. Other status
codes render the core view.

## SEO templates

`{=minMoney}` in tree-type meta templates is replaced with the listing's
`lowPrice` (positive prices only). When the listing has no priced products the
phrase «цены/цена/стоимость от {=minMoney}» is removed instead of printing
«от 0 р.».

## Public URL rules

Element, brand, collection and saved-filter pages end with
`<code>-<id>`, `<code>-b<id>`, `<code>-c<id>` and `<code>-f<id>`. In
`skeeks/cms-basic-shop` the rule order is `saved-filter`, `content-element`,
`shop-brand`, `shop-collection`, `seo`, `tree`. A broad rule must not claim a
path it cannot prove: `UrlRuleContentElement` accepts the legacy `<id>-<code>`
format only when an element with exactly that id and code exists (since
`skeeks/cms` 6.4.9.87), otherwise it returns `false` so brand and collection
paths whose code starts with digits (`1721-…-b58`, `9512-c1260`) reach their
own rules. New rules follow the same contract instead of depending on order.

A rule whose `parseRequest` returns path parts as route params (`code` of
brand and collection rules) puts them into the request GET, so pagination and
`Url::current()` pass them back to `createUrl`. `createUrl` must drop every
param already encoded in the path (`UrlRuleBrand`/`UrlRuleCollection` drop
`id`, `model` and `code` since `skeeks/cms-shop` 3.2.7.46), otherwise every
listing link gets a duplicate `?code=` address. `CanUrl` builds the canonical
form through the same rules, so old `?code=` addresses then get one 301 to
their clean pair with `page`, view mode and minor params kept.
