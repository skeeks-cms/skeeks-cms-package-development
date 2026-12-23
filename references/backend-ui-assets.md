# Backend UI assets and payload

Use this reference when changing CSS/JS ownership, backend or cabinet shells,
theme assets, icon providers, or page-level asset registration.

Executable AssetBundle classes remain the source of truth. Measurements below
describe the verified `skeeks.com` backend/UPA state on 2026-07-29 and should be
remeasured after structural changes.

## Current dependency boundary

The shared semantic UI entry point is `skeeks/cms-backend`:

- `BackendThemeAsset` publishes `theme.css`;
- `BackendCoreAsset` owns the product-neutral Yii/SkeekS JavaScript and
  Bootstrap behavior providers;
- `BackendUiAsset` publishes `ui.css` and depends on
  `BackendCoreAsset` and `BackendThemeAsset`;
- `BackendShellAsset` publishes shared content/shell geometry from
  `shell.css`;
- `BackendAppAsset` publishes the common shell application behavior
  (`backend-blocker.js`, PJAX/tooltip/form behavior and data-driven quick
  access) and depends on the shell plus native backend-window compatibility;
- `BackendShellHeaderAsset` and `BackendShellMenuAsset` publish the common
  header and sidebar/menu layers;
- `BackendIframeAsset` owns product-neutral same-origin iframe communication;
  Admin and UPA register it directly, while `UnifyAdminIframeAsset` may remain
  only as a thin legacy alias without the Unify administration runtime;
- `BackendLegacyIconAsset` is the opt-in Font Awesome bridge for controllers
  not yet migrated to `BackendIcon`; it is compatibility, not the icon
  contract for new UI;
- `BackendAsset` publishes `backend.css` and depends on
  `BackendUiAsset`, the grid asset and the SkeekS JS foundation;
- form and filter bundles depend on the semantic UI but remain
  widget-level assets.

The default backend accent palette is shared by administration and new
cabinet themes. Its standard SkeekS pair is `#ee4d7d` primary plus `#efd740`
secondary in light mode and `#f06f91` plus `#efd740` in dark mode. The primary
accent owns active/focus states and the first primary-action gradient stop;
the secondary accent owns the second stop. Keep the corresponding hover,
contrast, soft, border and focus defaults in `theme.css`. A project that wants
this standard palette must not repeat it in its theme file. Verify the computed
palette in both administration and UPA whenever the shared defaults change.

The standard backend button contract also belongs to `theme.css`. Its default
primary action uses a gradient derived from `--sx-color-accent` and
`--sx-color-accent-secondary`, so the palette editor updates both gradient
stops and the accent-colored shadows during live preview. Text contrast is
chosen against both stops. It has a 42px medium
height, 8px radius, 600 weight, no reserved border and shared normal, hover and
active shadow/brightness states. Secondary buttons use the semantic surface,
border and soft-accent hover tokens. Admin/UPA/project styles must not repeat
these `--sx-button-*` defaults or add later generic `.btn`/`.btn-primary`
rules; customize only an intentional product variant through semantic tokens.

`BackendUiAsset` is the compatibility entry point. Existing controllers and
widgets may keep depending on it. Do not make consumers register both
`BackendThemeAsset` and `BackendUiAsset`.

`BackendComponent` owns creation and installation of a configured backend
theme and exposes a protected configuration hook. Keep its base `themeClass`
nullable so legacy backends remain untouched. Standard Admin and UPA
components opt in and own their scope, palette, header mode and lazy
customizer defaults; projects normally replace only `themeClass` instead of
repeating the assembly in `beforeRun` handlers.

Keep the Bootstrap dependency explicit through
`BackendUiAsset -> BackendCoreAsset`. Domain widgets
may register semantic UI before the main layout is rendered; without this
edge, their registration order can publish `theme.css` and `ui.css` before
Bootstrap and let the later base stylesheet overwrite button, form, dropdown
or modal adapters. The active theme may replace Yii's `BootstrapAsset`, but
the resolved base provider must still precede both semantic files.

The administration compatibility graph remains rooted in
`UnifyAdminAppAsset`, but the reusable shell CSS is owned by `cms-backend`.
The ordered chain is:

1. `UnifyAdminAsset` and shared JS/plugin providers;
2. `BackendThemeAsset` and `BackendUiAsset`;
3. `UnifyAdminLegacyAsset`;
4. `BackendShellAsset`;
5. `UnifyAdminThemeAdapterAsset`;
6. optional `BackendShellHeaderAsset` and `BackendShellMenuAsset`.

`UnifyAdminCompatibilityAsset` owns that legacy ordering.
`UnifyAdminCoreAsset` is now only a compatibility composition of
`BackendCoreAsset` and `BackendLegacyIconAsset`; it must not own another copy
of Yii/SkeekS, Bootstrap or icon behavior. Fancybox is not a core shell
provider. The Malihu scrollbar provider is legacy-only and belongs to
`UnifyAdminLegacyAsset`.

`UnifyAdminThemeAdapterAsset` must contain only real Unify/Fancybox bridges.
Shared radii, historical color aliases, neutral background helpers, buttons,
page navigation and quick-access tokens/styles belong to `cms-backend` even
when the Unify adapter happens to load after them. On 2026-07-30 the adapter
was reduced to its Unify variable aliases, Fancybox palette and legacy
`u-side-nav*` dark-mode selectors; its source dropped to 4,842 bytes. Preserve
computed light/dark values before removing a duplicate rule.

The historical opt-in compact Unify chain was:

1. `BackendCoreAsset` plus the opt-in `BackendLegacyIconAsset` bridge;
2. `BackendThemeAsset`, `BackendUiAsset`, `BackendShellAsset` and
   `BackendAppAsset`;
3. `UnifyAdminThemeAdapterAsset`;
4. `UnifyAdminCompactAppAsset`;
5. optional `UnifyAdminCompactHeaderAsset` and
   `UnifyAdminCompactLeftMenuAsset`.

It omits `UnifyAdminLegacyAsset`, `unify-admin.min.css`, remote Open Sans and
HS Admin Icons. Migrated layout/menu markup emits only semantic
`sx-shell-menu*` hooks. Old `u-side-nav*` selectors may remain only in the
temporary compatibility asset for HTML that has not yet migrated; do not emit
both class families from the shared renderer.

The standard administration chain is now:

1. `BackendAdminAppAsset`;
2. `BackendAppAsset` plus the explicit `BackendLegacyIconAsset` bridge;
3. `BackendAdminHeaderAsset` and `BackendAdminMenuAsset`;
4. shared `BackendShellHeaderAsset` and `BackendShellMenuAsset`.

It receives jQuery/Bootstrap providers, the conditional SortableJS adapter,
the native `BackendWindow`,
the semantic theme and shell directly from `cms-backend`. It does not publish
`unify-theme.css` or Unify JavaScript on the standard signed-in shell.
`cms-backend-admin` also owns `unauthorized`, `main-empty`, `AuthWidget` and
their guest asset, so neither its Composer graph nor its standard path map may
depend on `cms-theme-unify-v2`. Keep Unify only as an explicitly selected
legacy compatibility theme.

Only the legacy compatibility chain additionally pulls in the custom
scrollbar, `unify-admin.min.css`, remote Open Sans and HS Admin Icons.

Project assets then add brand/project CSS. On `skeeks.com`, both the normal
administration and client cabinet are verified direct backend consumers.
`ClientPortalTheme` extends
`BackendTheme`, its project path map falls back directly to
`@skeeks/cms/backend/views`, and
`ClientPortalAsset -> BackendAppAsset + BackendLegacyIconAsset`. The rendered
UPA collections publish no Unify CSS or JavaScript. `Blocker`, the shell
application runtime, native action window, jQuery/Bootstrap providers, shared
select field and scroll pager all come from `cms-backend`. Font Awesome
remains an explicit temporary icon-compatibility edge, not an Unify theme
dependency.

`BackendBrandAsset` must contain only brand values and exceptional
project geometry. On 2026-07-29 the `skeeks.com` backend stopped publishing
its historical project `app.css`: 58 of its 71 selectors were already owned
by shared `shell.css`, and the remaining reusable empty-layout, breadcrumb,
task-description and worker-preview contracts were moved into
`cms-backend`. The universal `.sx-now-hide` utility moved into `ui.css`.
The final `.u-header-logo-toggler` adjustment had no matching node in the
rendered administration, hosting or UPA shells and was removed on 2026-07-31.
The brand bundle is intentionally empty until the project has an actual brand
token or exceptional rule; it must not publish a placeholder stylesheet.
Together these changes removed the historical project stylesheet from both
UPA and administration without clearing published assets. Populated UPA
services, the administration task controller, the hosting server collection
and all five true-empty UPA service screens returned `200` without it.

Do not keep a project stylesheet merely because an old layout historically
registered it. Compare its selectors with the shared shell, move only
reusable missing contracts to their owning package, remove the dependency
edge, and verify the final HTML no longer publishes the file. Leave genuinely
project-specific brand rules in the project bundle.

Screen-specific portal CSS must follow the same ownership rule. The
`skeeks.com` client dashboard styles are published by
`ClientPortalDashboardAsset`, which depends on the global
`ClientPortalAsset` and is registered only by `upa-home`. Moving the dashboard,
service-summary, support-card and account-link selectors reduced the global
`client-portal.css` from 36,581 to 32,816 raw bytes; the 3,836-byte dashboard
file is absent from sites, bills and support. Verify both themes after a split
and restore the user's original theme preference when the check is complete.

The GPD and supplier-store detail screens use the same pattern.
`ClientPortalGpdAsset` depends on `ClientPortalAsset` and owns the
`sx-gpd-*`, `sx-store-*` and minimum-quantity presentation. It is
registered by the GPD model actions and the supplier-store card, but not by
their standard collection indexes or unrelated UPA sections. This reduced the
global `client-portal.css` from 32,816 to 25,265 raw bytes; the conditional GPD
file is about 7.6 KB raw. Repeated GPD action styles must be consolidated in
that asset instead of emitting identical per-view `<style>` blocks. The
verified `upa-gpd` and `upa-gpd-store` cards render correctly in both themes,
while both collection indexes omit the conditional stylesheet.

The old `UnifyAdminAppAsset`, `UnifyAdminHeaderAsset` and
`UnifyAdminLeftMenuAsset` class names remain compatibility entry points.
`UnifyThemeAdmin` remains an explicit opt-in subclass for products that still
need legacy Unify layout adapters.

Every backend theme exposes these shell hooks:

- `appAssetClass`;
- `headerAssetClass`;
- `leftMenuAssetClass`.

`BackendTheme` defaults them to shared backend assets. `AdminTheme` defaults
them to the thin `cms-backend-admin` entry points. A compatibility theme must
override all related edges consistently; overriding only the root bundle while
leaving legacy header/menu bundles can pull the old graph back in.

The `cms-backend-admin` administration path map overrides the theme header
view with its own `src/views/layouts/_header.php`. That view must resolve and
register `$theme->headerAssetClass`. Its fallback is
`BackendAdminHeaderAsset`; never hard-code `UnifyAdminHeaderAsset` into the
standard administration view.

Widget-owned compatibility CSS must consume the same semantic variables.
For example, the shared `cms` DualSelect owns `.sx-sortable-list`; its list,
items, borders, hover state and separator use `--sx-color-*` tokens with
legacy color fallbacks. Verify DualSelect inside the filter-settings
`BackendWindow` in both themes: hard-coded white list backgrounds make the
dark-theme labels unreadable even though the drawer itself is correct.

Small model-card data matrices belong to `BackendUiAsset`, not to a shop,
CRM or project view. Use `.sx-data-table-wrapper` plus
`table.sx-data-table` for horizontal price, stock, supplier and similar fact
tables; use `.sx-detail-section` for adjacent characteristics or description
blocks. They deliberately reuse the `--sx-detail-view-*` and canonical
surface tokens so a cabinet can customize the shared palette without another
component-specific token graph. The 2026-07-30 product-card check preserved
the original light white/`#f9f9f9` presentation and resolved dark headers,
cells, borders, empty values and section surfaces semantically.

Remove `cms-theme-unify-v2` from a consumer only after every provider and view
edge is owned elsewhere. The verified order was: move jQuery/Bootstrap,
SelectField, ScrollPager, action windows and selective jQuery UI Sortable into
`cms-backend`; move administration slots/assets into `cms-backend-admin`;
switch the theme class and path map; then remove the Composer dependency.
Keep `UnifyThemeAdmin` available for explicit legacy consumers.

## Verified payload baseline

The measured `upa-support` page contained about:

- 1,331 KB known global CSS, about 166 KB gzip, excluding the unavailable
  local measurement of Font Awesome and the remote Open Sans files;
- 141 KB screen/widget CSS, about 25 KB gzip, for the grid, filters,
  Select2, JQuery UI and related widgets;
- roughly 1.47 MB known CSS total, about 192 KB gzip, before Font Awesome.

The dominant global file was:

- `unify-admin.min.css`: 873,439 bytes, about 93,090 bytes gzip.

Other notable global files were:

- Bootstrap: 153,188 bytes, about 22,975 bytes gzip;
- `theme.css`: 62,516 bytes, about 8,350 bytes gzip;
- project `client-portal.css`: 47,410 bytes, about 7,529 bytes gzip;
- custom scrollbar: 42,839 bytes, about 3,983 bytes gzip;
- shared `shell.css`: 35,506 bytes, about 7,242 bytes gzip;
- `ui.css`: 31,638 bytes, about 5,259 bytes gzip.

A conservative source scan found 6,645 `g-*`/`u-*` classes in
`unify-admin.min.css`, while only 317 were referenced across the inspected
backend, theme and project sources. This is evidence for creating a compact
compatibility layer, not permission to purge selectors automatically:
classes may be supplied by installed packages, saved configuration or dynamic
markup.

After enabling the compact chain for UPA, verified local responses measured:

- empty `upa-support`: 18 CSS files and 538,606 raw bytes;
- populated/manager `upa-support`: 27 CSS files and 643,675 raw bytes;
- create form: 22 CSS files;
- none included `unify-admin.min.css`, HS Admin Icons or remote Open Sans;
- the normal admin task controller still included both legacy bundles.

The subsequently migrated `upa-sites` collection confirmed that screen assets
remain conditional:

- a true-empty customer response loaded 18 CSS and 21 JS files;
- a regular customer with one site loaded 19 CSS and 32 JS files and did not
  render the search widget;
- a showing manager with 50 rendered sites loaded 24 CSS and 55 JS files,
  including filters and manager/grid configuration behavior;
- the populated manager response contained 613,077 raw CSS bytes and 716,517
  raw JS bytes; it still omitted `unify-admin.min.css` and HS Admin Icons.

Do not compare only the largest manager screen with the empty shell. The
request-count difference is expected evidence that Grid, filter, sortable and
manager assets are being registered by their owning widgets rather than by the
cabinet globally.

The switch removes 873,439 raw bytes / about 93,090 gzip bytes from
`unify-admin.min.css` and 20,715 raw / about 3,058 gzip bytes from HS Admin
Icons, plus the external font request. The semantic icon/avatar/menu additions
were about 2.6 KB raw. Remeasure after further component migrations.

## Global versus conditional assets

Keep globally only what every shell render needs.

The following are screen/widget assets and should stay registered by their
own widgets:

- grid and backend collection behavior;
- search and filter forms;
- Select2 and Krajee adapters;
- the SortableJS adapter for editable collections;
- context menus;
- file input and specialized editors.

Structured surface CSS belongs to the global `BackendUiAsset`; it must not add
a page-specific request. New UI composes it through `BackendSurfaceWidget` and
the `sx-surface*` contract described in `surfaces.md`. `BackendPanelAsset`
remains a functional conditional bundle for installed `.sx-panel*` consumers,
while `.sx-block*` belongs to deprecated `BackendBlockAsset`. The UPA shell is
a clean reference consumer and depends on neither compatibility asset. The
standard Admin shell also no longer loads the block asset globally; installed
legacy views must register it explicitly. Do not add new component dependencies
or markup using those compatibility names.

Dashboard grid and layout CSS belongs to `AdminDashboardAsset` in
`cms-backend-admin` and is registered only on dashboard pages. Keep
`BackendSortableAdapterAsset` permission-scoped to dashboard editors. Charts,
maps, upload runtimes and specialized grids remain owned by their individual
widgets.

## Sortable ownership

Use `BackendSortableAdapterAsset` plus
`sx.backend.sortable.create(element, options)` for every new or migrated
backend sortable collection. The adapter owns the SortableJS provider,
normalized update events, connected-list groups, handles, cancel selectors,
item selectors and enable/disable/destroy lifecycle. Register it only when the
current user may reorder the collection.

Use `onUpdate`, not provider-specific `out`, `stop` or `update` callbacks, to
persist the final DOM order. Connected lists share an explicit group name;
scope that name to the owning widget when multiple instances may coexist.
Exclude action links, buttons and form controls from drag start. For file and
form widgets, rebuild submitted hidden/select values from the new DOM order
before firing their normal change workflow.

File-preview links are drag surfaces in the AjaxFileUpload gallery. Do not
exclude every `a` through its sortable `cancel` selector: the preview image is
inside a link, so that blocks sorting from the image and can send its native
drag to the upload drop zone as a duplicate file. Exclude `.sx-controlls` and
form controls instead. Verify dragging from the image itself, unchanged file
count, and agreement between DOM order and submitted select values.

`BackendSortableWidget` and `BackendSortableAsset` are deprecated on-demand
jQuery UI compatibility for `yii\jui\Sortable` callers that have not migrated.
The Unify `JuiSortableWidget`/`JuiSortableAsset` names are thin deprecated
aliases. Do not register these classes from new code or add their provider to
a global shell asset. Keep the backend container mapping only while remaining
legacy consumers still call `yii\jui\Sortable`; removing it early would make
those callers load Yii's full jQuery UI bundle.

Standard backend, Admin and UPA collections use
`skeeks\cms\backend\widgets\BackendScrollAndSpPager`; the Unify pager is only
a compatibility alias. Backend shop product and collection galleries use
`ShopAdminGallery` with the page-specific `AdminShopGalleryAsset`. Do not load
Slick, `UnifyThemeStickAsset` or the frontend Unify theme merely to make a
gallery sticky; full-image Fancybox remains its own conditional component.

Keep legacy vendor CSS that belongs to only one such widget out of the global
backend payload. Put its semantic adapter in the same widget asset after the
vendor file, map it to backend variables with safe legacy fallbacks, and test
the open state in both themes. `DaterangeInputWidgetAsset`, for example, owns
the daterangepicker popup adapter for its surface, arrows, calendars, range
options and active/in-range states through `--sx-calendar-*`, form and accent
tokens.

Never put a Select2 widget (`Select`, `AjaxSelect`, `AjaxSelectModel`) inside a
`<label>`: the click is repeated on the hidden native select and the browser
opens its own empty list next to the Select2 one. Wrap such a field in a `div`.
A test through `select2('open')` does not show this; click with the mouse.

Current Select2 renders the inline search of a multiple selector as a
textarea. The backend form adapter must override the ordinary textarea minimum
height for that internal field: an empty selector and a one-chip selector stay
at `--sx-form-control-height`, while additional chips wrap and grow the
selection container by content. Verify all three states and page overflow.

Active legacy Chosen consumers are covered by the same shared form boundary.
Keep their semantic adapter in `BackendFormAsset`, conditional on
`html[data-sx-theme]`, and cover both `sx-backend-form` and historical
`sx-form-admin` markup. The adapter must outrank the late
`chosen.bootstrap.min.css` asset and map the closed control, open dropdown,
inline search, results/highlight, multiple tags, focus and disabled states to
`--sx-form-*`, `--sx-color-*` and popup-shadow tokens. Verify closed, open and
selected-tag states in both themes on a real legacy consumer; do not move
Chosen styling into a project theme or require old forms to change markup.

`ScrollAndSpPager` must not register its IAS and simple-pagination bundles
when `pagination.pageCount <= 1`. The parent `kop\y2sp\ScrollPager` registers
IAS during `init()`, so the SkeekS subclass guards both `registerAssets()` and
`run()`. On the verified one-site cabinet this reduced the response from
19 CSS / 32 JS files to 18 CSS / 23 JS files, removing 6,204 raw CSS bytes and
about 50,230 raw JS bytes. A two-page collection retained IAS,
`AjaxLinkPager`, the pagination container and page-two rendering.

Keep the historical `grid-view` class on every standard grid in addition to
the semantic `sx-grid-view`, `sx-backend-grid` and `sx-collection-view`
classes. The installed IAS integration still targets selectors such as
`.grid-view tbody` and `.grid-view .pagination`; replacing rather than
augmenting that class silently removes the `Показать ещё` trigger while the
table itself continues to render. On 2026-07-29 this contract was verified in
both the administration task list and the UPA sites collection: a trigger
loaded the next page without a full navigation.

`BackendGridModelAction` already avoids rendering the filter widget when a
small list has no active filters and the current user does not manage backend
showings. Preserve this behavior: an unrendered widget must not register its
asset bundle.

`backendShowings=false` is an explicit opt-out, including for grids embedded
inside another model action. The shared grid view must neither render the
saved-showing tabs nor offer creation of a showing in that state. Guard both
the creation control and the tab iteration; do not rely on casting `false` to
an array after the display condition has already become true.

Fancybox is conditional and must be registered by the feature that actually
calls its API. Do not add it back to `UnifyAdminCoreAsset`. Known intentional
owners include the hosting legacy application, cashier, opt-in CMS toolbar
window, `UnifyHsPopupAsset`, Form2 popup flows and image/gallery views. A view
that calls `$.fancybox`, `.fancybox()` or emits `data-fancybox` behavior must
register `FancyboxAssets` itself; the shop collection and CMS content-element
gallery views are reference examples.

The separate legacy `cms-backend-admin\AdminAsset` still owns Fancybox
globally. Treat that package as an explicit migration boundary and verify its
generic previews/windows before removing the dependency there. Historical
Fancybox `preload` settings apply only to those remaining Fancybox flows; the
native BackendAction drawer does not use that option.

PJAX, filter and ordinary AJAX waiting states are owned by
`sx.classes.Blocker`, not by Fancybox. Theme their shared `.blockOverlay` in
`cms-backend` through `--sx-loading-overlay-background`,
`--sx-loading-indicator-color` and
`--sx-loading-indicator-track-color`. The overlay must remain translucent
enough to preserve page context, include one centered activity indicator,
support both themes and respect `prefers-reduced-motion`. Its background sweep
is a shared left-to-right progress cue; do not replace it with a project-level
opaque blocker or a fixed light overlay.

The Malihu custom scrollbar has already moved from `UnifyAdminCoreAsset` to
`UnifyAdminLegacyAsset`. Compact cabinets use native overflow while old admin
markup keeps the plugin. The removed compact payload is 84,905 raw bytes /
16,561 gzip bytes across its CSS, plugin JS and HS wrapper. When removing the
plugin from a compact shell, explicitly verify that long sidebars retain
`overflow-y: auto` and horizontal model-action rows retain native
`overflow-x: auto`.

## Inner scroll areas

Columns, panels and lists that scroll inside a section (mail folders, chat
lists, drawers, grids) share the thin trackless scrollbar of the shell
sidebar. `ui.css` sets it for every element under `html[data-sx-theme] body`
with zero specificity (`:where`), from the `theme.css` tokens
`--sx-scroll-width` (`thin`), `--sx-scroll-thumb`, `--sx-scroll-thumb-hover`
and `--sx-scroll-track` (`transparent`). The page scrollbar keeps the html
rule. Do not style `scrollbar-*` or `::-webkit-scrollbar` per section; tune
an exceptional area only through those tokens. The opt-in `.sx-scroll`
darkens the thumb while the pointer is over the area. Chrome ignores
`::-webkit-scrollbar` once `scrollbar-color` applies, so check the computed
`scrollbar-width`/`scrollbar-color` (headless screenshots hide scrollbars).

## Icon providers

Do not keep an icon-font bundle globally for one or two legacy glyphs.

Use `skeeks\cms\backend\helpers\BackendIcon` for new reusable backend controls.
It renders small semantic inline SVG icons with `currentColor`, an accessible
label when requested and no font or additional request. The shared registry
covers shell controls (search, settings, download, expand, plus, close,
vertical movement), mail and the activity feed event types listed in
`activity-feed.md`. Extend the registry by semantic name in the same 24px
outline style instead of pasting view-local SVG markup.

The saved-view tabs, filter search/settings controls and grid
download/settings/fullscreen controls are verified consumers. The expanded
filter editor also uses semantic SVG controls for reorder, remove and add;
do not restore Font Awesome there. Keep their hit-target geometry in shared
component CSS (`sx-icon-action` or the owning filter/grid control), not in the
SVG helper. Event handlers must accept clicks whose target is the nested SVG
or path.

## Navigation surfaces

Saved collection views and model-action navigation no longer depend on
Bootstrap `nav-tabs`. Use their semantic markup directly:

- collection showings: `sx-backend-showing-tabs`, `sx-tab`,
  `sx-showing-tab`;
- model actions: `sx-nav-model`, `sx-nav-model__item`,
  `sx-nav-model__link`.

This avoids Bootstrap borders and active-state geometry clipping wrapped
buttons. The backend default for model actions is one white rounded surface
with calm links and a fully rounded soft-accent active item. Icons and labels
use a shared flex gap. This is a `cms-backend` default for administration and
client cabinets; a project may change tokens, but should not recreate the
component geometry.

When embedding a standard controller action inside another model card, obtain
the required action directly with `$controller->createAction('index')` or
`$controller->createAction('create')`. Do not read it from
`$controller->actions`: model controllers intentionally expose model actions
through a separate collection, so that getter can omit `index` and `create`
and turn a valid nested tab into an access error.

The `skeeks.com` backend/UPA shell stopped registering
`UnifyIconSimpleLineAsset` globally after the remaining backend menu and
dashboard `icon-*` usages were migrated to the already loaded Font Awesome
provider. This removes:

- `simple-line-icons.css` (13,761 bytes, about 2,755 bytes gzip);
- the corresponding font preload;
- the 30,064-byte Simple Line WOFF2 transfer.

When removing another icon provider:

1. search PHP configuration and views, not only CSS;
2. migrate menu icon values and dynamically generated class strings;
3. register the old provider locally if an isolated legacy screen still
   needs it;
4. verify missing-glyph placeholders in both the admin and UPA shell.

Font Awesome is still widely used by legacy controller actions, navigation,
status controls and installed widgets. Do not remove its global bundle merely
because the first migrated collection page renders correctly. Treat its
removal as a separate payload stage:

1. inventory PHP configuration, generated class names, views and JavaScript;
2. migrate shared controls to `BackendIcon`;
3. move the old provider to narrow legacy bundles for remaining screens;
4. verify administration and UPA shells, simple and multi-action controllers,
   forms, drawers and third-party widgets;
5. remove the global bundle only after the compatibility usage reaches zero.

The 2026-07-29 source baseline found Font Awesome-related strings in 25 files
under `cms-backend`, 34 under `cms-theme-unify-v2` and 98 under `cms`, plus 52
project PHP files across the inspected `common` and `frontend` trees. The
published Font Awesome CSS was 59,305 raw bytes. A modern browser can select
the three WOFF2 files (brands, regular and solid), which together were 168,224
raw bytes; do not sum every EOT/TTF/WOFF/SVG fallback listed in the stylesheet
as if one browser downloads all formats. These counts justify migration, but
also show that removal is not yet a safe one-screen change.

The Fancybox-to-BackendWindow migration preserves the complete BackendAction
contract: right drawer and overlay, close behavior, browser history/URL state,
nested actions, PJAX and form submissions, responsive/mobile behavior and
light/dark synchronization between the parent document and iframe.

`BackendWindowAsset` in `skeeks/cms-backend` publishes
`backend-window.css`/`backend-window.js` and exposes
`sx.classes.BackendWindow`. Production shells also register
`BackendWindowCompatibilityAsset`, which maps `sx.classes.Window` to the native
implementation. Existing callers therefore keep using the standard
`sx.classes.backend.widgets.Action(...).go()` path; controller/view code must
not instantiate Fancybox or a project-specific drawer.

The isolated 2026-07-30 smoke test verified:

- a right-side same-origin iframe drawer without a `.fancybox-container`;
- opener widget events and closing from the iframe;
- two nested drawers with independent z-order and stack offset;
- restoration of page overflow and opener focus after the final close;
- semantic light and dark canvas/button colors;
- no JavaScript console errors from the native asset.

The drawer spinner ends when the frame document is parsed
(`readyState !== "loading"`, polled from the parent), not at the frame
`load` event. `load` waits for every image, and one image of a dead site in a
feed entry kept the spinner for 11 seconds. A cross-origin frame cannot be
polled: there `load` or an 8-second limit ends the spinner. The opener
widget is attached at both moments, so in-frame navigation still gets it.

The close control belongs to the drawer shell, not to iframe content. On
desktop it is placed completely outside the left edge of its panel: the
button's right edge touches the panel's left edge, so it never covers the
action header or model content. Every nested drawer moves a small step to the
right, becomes correspondingly narrower and carries its own close control with
it. On narrow/mobile viewports the control must move inside the panel so it
cannot leave the screen. The production compatibility check must cover:

- the first and second drawer geometry;
- `Escape` closing only the top drawer;
- backdrop closing the remaining drawer;
- body scroll restoration after the stack becomes empty.

The production switch was verified on 2026-07-30 on ordinary
`upa-support` and administration task pages: neither page loaded Fancybox CSS
or JavaScript; a real support-task click opened one native iframe drawer with
no `.fancybox-container`. Continue regression checks for outside-click,
Escape, history/back-forward restoration, create/update form success, PJAX
refresh, mobile width and representative object-card links.

Old `.sx-fancy-container` rules and historical Window sources may remain while
the separate legacy shell is supported. Remove them only after a usage check
shows that no retained Fancybox/legacy window flow consumes them.

Fontello is not part of the backend Font Awesome contract. The historical
`FontAwesomeAsset` also loads `FontAwesomeIconsAsset`, whose separate font
contains only the compatibility glyphs `fa-max`, `fa-dzen` and `fa-rutube`.
Keep that public asset behavior for site themes and social links, but make
backend shells depend on `FontAwesomeCoreAsset`. The core bundle owns
`all.min.css` and the three Font Awesome preloads without the optional
Fontello dependency.

This boundary was verified on 2026-07-30:

- no `fa-max`, `fa-dzen` or `fa-rutube` usage existed in `cms-backend`,
  the Unify admin shell, `skeeks/cms` backend sources or the inspected
  `skeeks.com` UPA/backend sources;
- UPA home, populated UPA support and the admin task controller retained
  Font Awesome and omitted `fontello.css`;
- UPA and administration were checked in both themes and restored to the
  original dark preference;
- the public `FontAwesomeAsset` still depends on `FontAwesomeIconsAsset`.

The split removes one stylesheet request and 1,905 raw / about 857 gzip bytes
from every backend shell response. The 3,068-byte Fontello WOFF2 can also no
longer be requested by backend markup; browsers previously fetched it only
when one of its three glyphs was actually rendered.

## Verify the active presentation owner before splitting CSS

A controller converted to `BackendModelStandartController` may no longer render
its historical project view even when that view remains in the repository.
Do not register a route-specific asset in a view merely because its selectors
and markup names match the route. First inspect the actual response DOM and the
controller action configuration.

The UPA support route is the reference case. Its active collection is configured
by `UpaSupportController::actions()` and renders the shared semantic
`sx-collection-cell*` contract. The old
`frontend/views/upa-support/index.php` still contains
semantic `sx-*` fallback markup, but is not the owner of the current index
response. Registering an asset there produces no stylesheet in the live page.

Once the active DOM was verified, the obsolete support-only selectors were
removed from global `client-portal.css` instead of being moved into another
bundle. This reduced the global file from 25,265 to 23,127 raw bytes without
adding a request. The populated support collection retained its 42px circular
entity media, compact stacked title/caption and client presentation in both
light and dark themes.

For every proposed route split:

1. inspect the live DOM and loaded stylesheets;
2. identify the PHP action/widget that produced that DOM;
3. search selectors outside published `web/assets`;
4. distinguish an active route owner from an archived view;
5. only then choose between conditional ownership and deletion.

The same rule applies to project branding bundles. On skeeks.com,
`BackendBrandAsset` is now an empty extension point: the last 223-byte
`custom-theme.css` targeted only the retired `.u-header-logo-toggler` and had
no live administration, hosting or UPA consumer. `ClientPortalAsset` therefore
does not depend on it. The project `BackendAppAsset` depends directly on
`BackendAdminAppAsset` plus this optional brand hook, never on
`UnifyAdminAllAsset`; an empty hook must not create a request.

Empty-layout model cards are another conditional layer. The UPA backend
`beforeRun` hook can inspect
`BackendUrlHelper::setBackendParamsByCurrentRequest()->isEmptyLayout` before
rendering. Register `ClientPortalActionAsset` only when that flag is true.
The action asset depends on `ClientPortalAsset` and owns the `body.sx-empty`
model title, action tabs and drawer spacing. Keep the corresponding
`body:not(.sx-empty) .sx-content-model-actions` rules in the global file for
full-page model presentations.

On skeeks.com this split reduced global `client-portal.css` from 23,127 to
22,201 raw bytes (3,847 gzip). The 1,589-byte action file (526 gzip) is absent
from collection/dashboard responses and present on direct view/create URLs
with the empty-layout backend parameters. Verify at least one object card and
one create form in both themes; checking the list alone cannot validate this
contract.

Small route-specific compatibility fixes follow the same pattern. The
Krajee datepicker adjustments for `.field-user-birthday_at` belong to
`ClientPortalProfileAsset`, not to every cabinet page. The UPA backend
`beforeRun` event fires before the current controller is always available, so
project routing conditions at that point must use the stable request
`pathInfo` (for example `/upa-personal/`) rather than assuming
`Yii::$app->controller->id` is already set.

This profile split reduced global `client-portal.css` again from 22,201 to
20,701 raw bytes (3,591 gzip). The 1,499-byte profile file (494 gzip) is loaded
only by `upa-personal` routes. Verify the birthday input padding and both
42px calendar/remove controls in light and dark themes after changing the
route condition.

## Target ownership

The package boundary is:

- `skeeks/cms-backend`: theme tokens, semantic controls, collection/grid/list
  presentation, forms, filters and the reusable backend/cabinet shell,
  including header/menu CSS, menu behavior and semantic menu renderers;
- `skeeks/cms-theme-unify-v2`: temporary Unify compatibility and legacy
  adapters while old markup is being migrated; it is not a target dependency
  for the semantic shell and must not receive new reusable UI behavior or
  renderers;
- project: brand token values, client-specific shell composition and genuinely
  unique product blocks.

Moving a file between packages without changing the dependency graph does not
reduce payload. First establish the owning asset, then migrate consumers, then
remove the compatibility dependency.

## Shared shell geometry

Keep shell structure in `cms-backend` and parameterize product differences
through these root variables:

- `--sx-shell-top-offset`;
- `--sx-shell-sidebar-width`;
- `--sx-shell-main-end-gutter`;
- `--sx-shell-content-max-width`;
- `--sx-shell-content-padding`;
- `--sx-shell-main-bottom-padding`;
- `--sx-shell-mobile-content-top-padding`.

The shared shell also exposes presentation variables for product-level tuning
without a second stylesheet implementation:

- header: `--sx-shell-header-inline-padding`,
  `--sx-shell-header-brand-gap`, `--sx-shell-header-context-gap`,
  `--sx-shell-header-actions-gap`,
  `--sx-shell-header-caption-margin`, `--sx-shell-header-caption-padding`,
  `--sx-shell-header-action-height` and
  `--sx-shell-header-action-inline-padding`,
  `--sx-shell-header-icon-size`, plus
  `--sx-shell-header-avatar-size` and the
  `--sx-shell-header-profile-*` family;
- comfortable sidebar: `--sx-shell-sidebar-comfortable-padding`,
  `--sx-shell-sidebar-comfortable-mobile-padding`,
  `--sx-shell-sidebar-item-gap`, `--sx-shell-sidebar-link-padding`,
  `--sx-shell-sidebar-nested-link-padding`,
  `--sx-shell-sidebar-support-margin` and
  `--sx-shell-sidebar-support-padding`;
- centered footer: `--sx-shell-footer-gap`,
  `--sx-shell-footer-link-gap`, `--sx-shell-footer-padding` and
  `--sx-shell-footer-mobile-padding`.

`BackendTheme` defaults to `sx-shell-sidebar--comfortable`; the standard
administration theme explicitly selects `sx-shell-sidebar--default` to retain
its dense navigation. A cabinet may override these variables from its
brand/theme variable asset without copying the
shared `.sx-main`, `.sx-main-col`, `.sx-content-wrapper`, `.sx-sidebar` or
`.sx-sidebar-inner` implementation. Set the main end gutter to zero when the
cabinet does not render the administration quick-access rail; otherwise the
historical `64px` reservation remains as empty space.

The 2026-07-30 runtime check on `skeeks.com` verified the same token contract
on `/~upa/upa-support` and `/~sxx/cms/admin-cms-task/index`. UPA resolved to a
`64px` top offset, `264px` sidebar, `1440px` content maximum and no end gutter;
administration retained `65px`, `250px`, no content maximum and a `64px`
quick-access gutter. Both pages switched dark to light and back to the stored
dark choice without horizontal overflow or console errors.

Sticky parts of a page (a folder column, a list head) stick to the viewport
under the fixed header: `top: var(--sx-shell-top-offset)`. The shell wrapper
`.sx-main-wrapper` has `overflow: hidden`, which makes it a scroll container
and silently disables `position: sticky` for everything inside. Verified on
2026-10-21 in the `cms-communication` "Почта" screen: a section that needs
sticky scopes `overflow: clip` (same clipping, no scroll container) to its own
page in its own asset, e.g. `.sx-main-wrapper:has(.sx-mail)`. Changing the
shared shell rule is a `cms-backend` decision that needs the owner's approval
and a check of every cabinet.

Treat the current `skeeks.com` UPA visual presentation as a regression
baseline while moving shell ownership into `cms-backend`. This stage is an
architectural refactor, not a redesign. Preserve:

- the dark `64px` header, logo/cabinet caption and right-side action order;
- the white `264px` sidebar, calm menu density, soft-accent active item and
  bottom help block;
- the `1440px` centered content canvas, heading hierarchy and whitespace;
- the search/filter row, raised collection surface, compact table density,
  status chips and branded primary action;
- current light/dark colors, radii, borders, shadows and responsive behavior.

Shared renderers may replace project partials and CSS only when before/after
screenshots and computed geometry show that the visible result remains
equivalent. Any intentional visual change is a separate product decision and
must not be bundled into shell extraction.

## Backend theme and outer layout ownership

The reusable theme PHP contract is
`skeeks\cms\backend\themes\BackendTheme`. It owns:

- `themeMode`, its storage key, client-selection permission and normalization;
- the transitional `color_scheme` alias for existing configurations;
- root, header and menu asset hooks;
- logo title/source/link hooks;
- semantic header and sidebar modifier hooks;
- the default path map entry for `@skeeks/cms/backend/views`.

Its default root bundle is `BackendAppAsset`, so a new product theme receives
the semantic UI, shell and common application behavior without choosing an
Unify application asset. Legacy icons remain opt-in.

Product themes should extend this class directly when they no longer require
legacy providers. The standard administration uses
`skeeks\cms\admin\themes\AdminTheme`, which directly extends it and adds only
administration assets/slots and the `AdminSelectField` compatibility alias.
`UnifyThemeAdmin` extends it only to supply temporary Unify asset defaults,
default logo and remaining legacy-only mappings.
Do not add another copy of theme-mode or shell properties to an Unify or
project subclass.

Project administration themes should subclass `AdminTheme`, point
`appAssetClass` at a thin project bundle whose first dependency is
`BackendAdminAppAsset`, and add only an optional brand asset after it. A
backend component selects such a project theme through its `themeClass`; do
not install it from a module-level `beforeRun` hook or compensate by registering
an Unify-dependent project bundle during `EVENT_END_BODY`. Product-specific
theme classes, component IDs and context bars are documented by their owning
package; they consume this same shell contract.

`BackendTheme::initBeforeRender()` owns the product-neutral runtime provider
bootstrap. It maps Yii jQuery/Bootstrap bundles to `BackendJqueryAsset`,
`BackendBootstrapAsset` and `BackendBootstrapPluginAsset`, selects
`BackendSelectField`, maps Bootstrap 3 form/alert/modal entry points to the
supported Bootstrap 4 implementations and normalizes LinkPager classes. Its
`yii\jui\Sortable` mapping is a deprecated fallback only;
`BackendSortableWidget` owns the selective jQuery UI asset for remaining
legacy callers. Old Unify widget/asset class names are thin compatibility
subclasses. `UnifyThemeAdmin::initBeforeRender()` must call the parent and add
only its select-field compatibility mapping; it must not repeat the inherited
Sortable mapping. Product themes must not duplicate this provider
configuration.

The common document and content composition is
`@skeeks/cms/backend/views/layouts/main.php`. The historical Unify
`layouts/main.php` is a thin view alias only. Active backend/cabinet path maps
must search in this order:

1. product or administration slot overrides;
2. `@skeeks/cms/backend/views`;
3. temporary Unify views only in an explicitly selected compatibility theme.

The common layout exposes `data-sx-shell-layout="backend"` on the document
root as a runtime ownership marker. It registers the configured root asset,
pre-registers shared header/menu assets before `<head>`, applies the no-flash
theme bootstrap, composes the shared sidebar and common controller/model
action regions, and renders product slot views for brand/context/actions and
exceptional integrations.

The outer shell flex geometry is semantic: `sx-main-wrapper` and
`sx-main-col` own display, sizing and zero-gutter behavior. Do not add
Bootstrap `row`, `no-gutters` or `col` back to the common layout. The
2026-07-30 migration preserved the exact desktop rectangles on both reference
pages: UPA `264px + 1001px`, administration `250px + 1015px` at a `1265px`
viewport, with zero horizontal overflow.

Optional product context before the shell columns uses
`sx-shell-context-bar`, `__link` and `__actions`. Its structure, responsive
stacking, palette and focus state belong to `shell.css`; a project supplies
only destination, label and domain actions. Do not rebuild this strip with
Unify `u-side-*`/`g-*` utilities or inline spacing. The `skeeks.com` VPS
branch and generic return-to-cabinet branch were migrated to this contract
while the ordinary UPA branch continued to render only its navigation
backdrop.

`@skeeks/cms/backend/views/layouts/_menu.php` is the default semantic menu
slot. It resolves the configured menu asset hook and delegates recursive HTML
to `BackendShellMenuWidget`. The old Unify `_menu.php` view is an alias only.

The backend package also owns product-neutral defaults for `_header.php`,
`_breadcrumbs.php`, `_before-content.php`, `_before-menu.php`,
`_after-menu.php`, `_container-begin.php`, `_modals.php` and `_end-body.php`.
The default breadcrumbs contain no hosting, CRM or other product branches.
Administration-only mobile schedule markup lives in
`cms-backend-admin/views/layouts/_before-menu.php`. Product path-map entries
may override these slots, but theme packages must not become their functional
owner.

Administration quick-access data/markup and SkeekS administration footer
content live in `cms-backend-admin/views/layouts/_quick-access.php` and
`_footer.php`. The shared quick-access behavior and footer frame remain in
`cms-backend`. Historical Unify views are aliases only. Use
`data-sx-slot-owner="cms-backend-admin"` as the runtime ownership marker when
verifying the active administration path map.

Backend components must call `initBeforeRender()` on the instantiated theme
class (`$theme::initBeforeRender()`), not hard-code
`UnifyThemeAdmin::initBeforeRender()`. The base method installs the
backend-owned product-neutral providers; compatibility subclasses may add
only their legacy providers. This allows a backend theme to operate without
loading Unify bootstrapping.

The 2026-07-30 runtime migration verified both
`/~upa/upa-support` and `/~sxx/cms/admin-cms-task/index` on the backend-owned
layout. Both retained their desktop geometry, stored dark mode, shared font
stack and zero horizontal overflow. The UPA mobile shell was also verified at
375px: the sidebar moved from `-264px` to `0`, updated `aria-expanded`, closed
on Escape and produced no horizontal overflow. The active sidebar/menu HTML
contained no `u-*`, `u-side-*` or `g-*` class tokens.

After the shell application move, both pages published
`backend-blocker.js`/`backend-app.js` from `cms-backend` and no longer
published the historical Unify copies. The administration quick-access panel
was opened and closed through the moved runtime; both pages retained dark
mode, zero legacy class tokens and zero horizontal overflow. Font Awesome
compatibility was also resolved through `BackendLegacyIconAsset` while the
old Unify class remained a thin inheritance alias.

After direct UPA detachment, `ClientPortalTheme` published no
`unify-theme.css` and no Unify JavaScript. The populated support sample
dropped to 24 CSS and 47 JavaScript requests while retaining the exact
`64px` header and `264px` sidebar geometry.

Customer cabinets depend directly on `BackendAppAsset` and use the same
`BackendShellHeaderAsset`, `BackendShellMenuAsset`, shell widgets and layout
contract as the administration area. Do not introduce a second cabinet shell
asset or copy shell geometry into `client-portal.css`. A project cabinet asset
normally publishes only its token/brand file and exceptional product screens;
customize shared geometry or branding through `--sx-*`. Product-specific
header links and account actions remain slot content, but their wrappers must
follow the standard backend header markup.

Legacy project service-status renderers may keep
`sx-cabinet-service-status` with semantic success/danger/info modifiers, but
their geometry must live in a conditional project asset registered by the
owning controllers. The global backend shell must not publish that adapter on
every cabinet page. Map its colors to the common status tokens and do not
preserve `u-tags-v1`, `g-bg-*` or inline status colors.

On 2026-08-05 the skeeks.com split moved the site/hosting status adapter to
`BackendSiteStatusAsset`, the monitoring summary to
`ClientPortalSitesAsset`, and the order filter row to
`ClientPortalOrderAsset`. The latter two are registered by their owning views;
unrelated support pages publish none of the three stylesheets. The former
global `cabinet.css` was then removed after the portal adopted the standard
backend shell markup directly. On 2026-08-06 its reusable comfortable menu,
header action/caption and centered footer geometry moved into the semantic
shell assets and the variables documented above were added to `theme.css`.

After direct administration detachment,
`cms-backend-admin\AdminTheme -> BackendTheme` published no Unify CSS or
JavaScript. The populated task reference loaded 26 CSS / 64 JavaScript
resources, retained its exact `65px` header, `250px` sidebar, Inter stack,
stored light/dark choice and zero horizontal overflow. Quick access still
opened/closed through `BackendAppAsset`. Migrated editable collections publish
the conditional backend-owned SortableJS adapter; the selective jQuery UI
modules remain only for deprecated callers.

The standard guest administration path is also independent of Unify.
`cms-backend-admin` owns `unauthorized.php`, `main-empty.php`, its
administration-specific `AuthWidget` and the small guest asset. The layout
uses the same pre-CSS theme bootstrap and `BackendThemeAsset`, so a stored
light/dark choice is applied before paint. Authentication endpoints and state
remain in `skeeks/cms`; only guest-screen composition and client behavior live
in `cms-backend-admin`. Do not move this widget into product-neutral
`cms-backend` while it knows CMS authentication providers and routes.

After migrating these views, `cms-backend-admin` has neither a Composer edge
to `cms-theme-unify-v2` nor a Unify path-map fallback. A clean guest browser
test verified the authorization page with zero Unify assets, zero
`u-*`/`u-side-*`/`g-*` class tokens, no console errors, working phone/email
switching and password visibility, and persisted dark mode. Old Unify theme,
compact asset and Sortable class names remain compatibility entry points only
for explicitly selected legacy themes and must not be dependencies of the
standard admin package.

The post-migration cross-check also covered populated standard collections
`/~upa/upa-sites` and `/~sxx/cms/admin-cms-company/index`, plus the real
empty-layout create URLs produced by both controllers. All four used the
backend layout marker and shared font, had no horizontal overflow, emitted no
legacy class tokens and produced no console errors. Both create forms retained
readable semantic surface/input colors in light and dark modes; empty layouts
correctly omitted the header and sidebar. Restore the stored user theme after
this matrix.

## Safe migration sequence

1. Inventory the actual AssetBundle graph and raw/gzip file sizes.
2. Separate theme foundation from semantic UI while preserving the old public
   entry point.
3. Replace isolated legacy icon/font dependencies.
4. Move reusable header/sidebar/content geometry into a backend shell asset.
5. Replace `g-*`, `u-*` and `u-side-*` classes in shared layouts and widgets
   with semantic `sx-*` classes.
6. Keep a temporary Unify compatibility asset for unmigrated packages.
7. Use compact asset hooks only for explicitly verified shells. Keep legacy
   compatibility opt-in and outside the standard administration dependency
   graph.
8. Remove a mandatory Unify dependency only after testing simple and
   multi-action controllers, empty/populated lists, filters, modals and
   light/dark themes, plus the guest authorization and lock screens.

The verified local matrix includes the compact UPA support and sites standard
controllers plus the legacy admin task and company standard controllers.
Check both themes for hard-coded white surfaces, keep the legacy admin
scrollbar wrapped, and confirm the compact shell does not publish Malihu.
Before interacting with the admin theme switch, dismiss idle-work or other
system modals: they may transparently cover the fixed header while the theme
button itself remains visible in the DOM.

Do not clear published assets as part of this workflow when timestamped asset
URLs already invalidate changed files.

## Semantic markup boundary

New and migrated backend shell HTML must expose only the SkeekS semantic
contract. Do not emit Unify utility or navigation classes such as `u-*`,
`u-side-*` or `g-*` from the shared header, sidebar, menu, content or footer
renderers. The same rule applies to project-era namespaces such as
`portal-*`: a migrated cabinet may use product-specific `sx-cabinet-*`,
`sx-gpd-*` or another precise `sx-*` component name, but its live HTML and
active CSS selectors must not keep a parallel non-semantic shell vocabulary.
Asset class and file names may remain stable compatibility entry points; the
restriction is about rendered classes and selector ownership.

The shared sidebar menu renderer is
`skeeks\cms\backend\widgets\BackendShellMenuWidget`. It consumes
`BackendMenuItem[]`, owns the recursive `sx-shell-menu*` HTML, registers
`BackendShellMenuAsset` and keeps submenu state in `--open` plus
`aria-expanded`. A legacy theme `_menu.php` may register its compatibility
bundle and delegate to this widget, but must not duplicate the renderer.

When `activeBranchesOnly` omits an inactive submenu from the DOM, the parent
link must not expose `data-sx-shell-menu-target`, `aria-controls` or
`aria-expanded` for that nonexistent node. It remains a normal navigation
link and reveals its children after navigation activates the branch. Emit the
toggle contract only when the corresponding `<ul>` is actually rendered.

The outer sidebar frame is owned by
`skeeks\cms\backend\widgets\BackendShellSidebarWidget`. It renders the
semantic `<aside>` and the `beforeMenu`, `menu` and `afterMenu` slots. The
widget always supplies `sx-sidebar sx-shell-sidebar`; a product theme may
return only an additional `sx-shell-sidebar--*` modifier from its historical
`slideNavClasses` hook. Do not return Bootstrap grid classes, `u-sidebar-*`
classes or `js-scrollbar` from a migrated theme.

Use `sx-shell-sidebar--comfortable` for a customer-facing cabinet and
`sx-shell-sidebar--default` for the dense administration navigation. Optional
help content belongs in the sidebar `afterMenu` slot and uses
`sx-shell-sidebar__support`, `__support-title`, `__support-text` and
`__support-link`; do not reintroduce a project `portal-sidebar-*` vocabulary.
Put the comfortable sidebar's visible right border on `.sx-sidebar-inner`,
not only on the outer `<aside>`: the full-width inner layer owns the sidebar
background and otherwise covers the outer element's final border pixel. Verify
the computed border and the rendered line in both themes; a computed outer
border alone is not sufficient visual evidence.

The shared sidebar uses native vertical overflow and the
`--sx-shell-sidebar-*` token family for background, text, muted/icon, border,
opened, active and special states. Keep `--sx-unify-sidebar-*` only inside the
temporary compatibility adapter for old HTML. The active UPA and
administration renderers must not depend on those aliases or on the Malihu
scrollbar plugin.

The shared header frame is
`skeeks\cms\backend\widgets\BackendShellHeaderWidget`. It owns the semantic
`<header> / surface / nav` structure and exposes `brand`, `context`, `actions`
and terminal `profile` slots plus option arrays for product modifiers. The
profile slot is appended inside the actions region without another structural
wrapper, so extracting account composition does not change established flex
geometry. Product themes should keep `_header.php` as orchestration and render
focused `_header-brand`, `_header-context`, `_header-actions` and
`_header-profile` partials; they must not duplicate the outer header structure.
The optional context slot receives the shared context gap only when its trimmed
content is non-empty, so desktop controls do not touch the brand and an empty
mobile partial does not reserve phantom space.
Brand captions use `sx-shell-header__brand-caption`; ordinary and icon-only
header links use `sx-shell-header__action` and the `--icon` modifier. These
classes replace Bootstrap grid/spacing utilities in migrated cabinet headers.
Semantic icon actions center their `BackendIcon` child through the action's
own flex geometry. Do not add the legacy absolute `sx-icon-centered` class:
it centers against an outer compatibility wrapper whose line box may be taller
than the 40px action and visibly shifts the glyph on hover.
Profile/account toggles are rendered by
`skeeks\cms\backend\widgets\BackendShellProfileWidget`; product partials own
only their menu items and identity data. The widget emits `sx-shell-profile`,
`__toggle`, `__avatar`, `__label` and `__chevron`. The canonical defaults are a
40px action/profile control, 31px avatar and 8px control radius; their geometry
comes from `--sx-shell-header-action-*` and `--sx-shell-header-profile-*`
variables, including the shared hover/open background state. Product CSS must
not restyle these dimensions or interaction states unless the product is
deliberately defining a different shell variant.
The verified `skeeks.com` UPA and standard administration both use this
composition while preserving their 64px and 65px visual baselines.

Compact header dropdowns use the shared `sx-shell-header__menu`,
`sx-shell-header__menu-item` and `sx-shell-header__menu-separator` contract.
Use it for quick-create and account/profile menus instead of keeping separate
admin and cabinet padding, width, hover and mobile positioning rules. Menu
icons use semantic `BackendIcon` SVGs at the same size. The 2026-07-30
cross-check verified 34px items in admin quick-create, admin profile and UPA
profile menus, full-width mobile popovers with 8px viewport insets, both
themes, zero horizontal overflow and no `portal-*`/Unify class tokens in UPA.

`BackendShellHeaderAsset` owns the mobile navigation behavior through
`data-sx-shell-nav-toggle` and `data-sx-shell-nav-backdrop`. The shared script
updates `aria-expanded`, the `sx-shell-nav-open` body state and the sidebar
`active` compatibility state, and closes on Escape. Do not register separate
inline jQuery click handlers in UPA or administration headers.

The shared footer frame is
`skeeks\cms\backend\widgets\BackendShellFooterWidget`. Products pass footer
content plus a semantic modifier. Use `sx-shell-footer--centered` for the
shared centered cabinet presentation and combine it with
`sx-shell-footer--sticky` only when the product layout intentionally keeps the
footer at the viewport bottom. Administration uses its own sticky modifier.
The old
`u-footer--bottom-sticky` class must not be emitted by migrated layouts.

The active `cms-backend-admin` header and the administration footer must also
keep their internal shell markup semantic. Use
`sx-shell-header__mobile-button`, `sx-shell-header__avatar`,
`sx-shell-header__label`, `sx-shell-hidden-*` and
`sx-shell-footer__*` contracts instead of Unify position, visibility, spacing
or color utilities. On 2026-07-30 the rendered administration header,
sidebar/menu and footer contained zero `u-*`, `u-side-*` or `g-*` class
tokens. Footer link color, 14px typography and list spacing remained equal to
the pre-migration computed baseline.

Task/work-state rows use `sx-row-in-work`. Keep `.g-bg-in-work` only as a CSS
compatibility alias for markup emitted by older installed packages; new PHP
views and JavaScript must add the semantic class. The migrated administration
task page rendered its active row with `sx-row-in-work` and contained no
remaining `u-*` or `g-*` tokens anywhere in the page DOM.

Administration dashboard widgets compose `BackendSurfaceWidget` and the
canonical `sx-surface*` contract. `AdminDashboardAsset` owns only the dashboard
grid, sortable hooks and fullscreen behavior and depends directly on
`BackendUiAsset`; it must not pull `AdminPanelAsset` or `BackendPanelAsset` into
the dashboard graph. Keep dashboard geometry in this page-level asset so
ordinary backend pages do not download it. Sortable and fullscreen behavior
use stable `data-sx-dashboard-*` hooks rather than surface structure classes.
Dashboard column movement uses the shared SortableJS adapter with an explicit
dashboard-scoped connected-list group and direct `.sx-dashboard-widget` item
selector.

Before removing an old class from live markup, move every required geometry,
responsive state and interaction hook to an equivalent `sx-*` selector and
verify the current appearance. Keep old selectors only in a temporary
compatibility adapter for screens whose HTML has not yet migrated; do not keep
both class families indefinitely on newly rendered nodes. JavaScript must use
stable `data-sx-*` attributes or semantic `sx-*` hooks rather than Unify class
names.

On `skeeks.com`, the visual reference for this cleanup is the existing UPA
shell, not a redesign. The header, sidebar, footer, profile menu, help block,
dashboard, standard data page and project GPD screens were migrated from
`portal-*` to `sx-shell-*`, `sx-cabinet-*`, `sx-page-*`, `sx-gpd-*` and
`sx-store-*` while retaining their current geometry and both themes. Runtime
checks on sites, support, orders, profile, dashboard and supplier-store index
reported zero `portal-*` class tokens.

## Typography tokens

The default backend/cabinet font stack is exposed as
`--sx-font-family-base` and currently matches the verified `skeeks.com` UPA:
`Inter, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif`.
`shell.css` applies this token to the document and makes buttons, inputs,
selects and textareas inherit it. Project CSS may replace the token for a
genuinely branded typeface; it must not repeat a body-and-controls selector.

The default stack does not require a bundled or remote webfont. Do not add a
large mandatory font payload merely to expose the `Inter` preference: the
system fallbacks are part of the contract. On 2026-07-30 the UPA retained its
existing computed family for body, heading, menu, controls and grid, while the
administration moved from legacy Open Sans to the same shared stack.

## Theme customization contract

Store user-editable themes through `BackendTheme::$palette`, not as arbitrary
CSS variables. Its stable partial `light`/`dark` schema is `accent`,
`accentSecondary`, `canvas`, `surface`, `surfaceMuted`, `text`, `textMuted`,
`border`, `success`, `warning` and `danger`. `BackendThemePalette` validates
hex inputs and derives state, soft, `on-soft`, `on-surface`, contrast, border
and focus variants. `accentSecondary` is limited to the second primary-action
gradient stop; old stored palettes without it fall back to the generated accent
hover color. Components consume derived tokens instead of changing or
duplicating editor input. Keep uploaded artwork and exceptional product
geometry out of the palette.

Scope stored customization by product (`admin`, `upa`, then future cabinets)
so one product does not silently recolor another. Use the normal component
settings cascade for user, site and defaults. Only administrators may change a
site/default value; resetting a user mode removes that mode's palette and
header override together and reveals the inherited value.

Expose a separate administrator-only shared reset for each color scheme. It
must be POST-only, require the same permission as applying settings for
everyone, ask for confirmation and remove the selected mode's palette and
header override together from the site/default level. It must not delete
personal overrides: users with their own palette keep it, while everyone else
falls back through the normal cascade to the package defaults.

Keep `BackendTheme::$headerModes` as the shared header configuration contract.
Store one `dark`, `light` or `theme` choice for each light/dark page mode;
resolve `theme` against the current page mode before rendering. Invalid or
missing values fall back to the shared dark header and must never reach CSS as
arbitrary values.

Keep the light/dark switcher in the normal shell payload, but lazy-load the
customizer drawer markup, CSS and JavaScript only when the user opens it.
Browser preview derivation must remain in parity with `BackendThemePalette`;
closing without saving removes preview CSS. Never expose raw `--sx-*` names as
editor fields.

Interpret `logoSrcLight` and `logoSrcDark` as logo variants for light and dark
header backgrounds, not page themes. Do not infer logo colors or apply
brightness/invert filters to uploaded artwork. `CmsSite::image_id` is the dark
header variant and universal fallback; `CmsSite::logo_light_image_id` is the
optional light-header variant. Resolve these once through
`AdminSettingsComponent::applyLogoSources()` for admin, UPA and future
cabinets.

## Toast notifications

`sx.notify.*` is the single public toast API for shared packages, Admin, UPA
and future cabinets. Preserve `defaul`, `notice`, `info`, `success`, `warning`,
`error` and `fail`; use `sx.notify.show(text, {type: ...})` when the role is
dynamic. The dependency-free runtime is
`skeeks\sx\assets\ComponentNotifyToast`; backend semantic mapping belongs to
`BackendNotifyAsset`. Do not add jGrowl, Toastr or a project-local toast
runtime to the standard asset graph.

The shared API may configure `duration`, `position`, `title`, `sticky`,
`closable`, `pauseOnHover`, `showProgress`, `maxVisible`, `actions`, `id`/`key`,
`image`, `onClick` and `onClose`; retain `life` and `header` aliases for old
callers. Use `allowHtml: false` for untrusted or user-provided content. Toast
surfaces, focus, offsets and state colors consume backend semantic variables.
Verify the legacy methods and extended API in Admin and UPA, both explicit
themes, mobile width, keyboard close, reduced motion and the absence of
`jquery.jgrowl.*` in the standard graph.

## Confirmation dialog

A question with its own words on the buttons («Снять» / «Оставить») uses
`sx.backend.confirm({title, text|html, ok, cancel, danger, onOk, onCancel})`
of `BackendConfirmAsset` (`backend-confirm.js`/`.css`, verified 2026-11-01 on
the task pin). It is a conditional asset, not part of `BackendUiAsset` or
`BackendAsset`: the page or widget asset that asks depends on it; a package
that supports an older `cms-backend` adds the dependency under
`class_exists()` and falls back to `window.confirm()`. The dialog consumes
`--sx-overlay-background` and `--sx-modal-*` (both themes), focuses «cancel»
first, cancels on Escape or a click outside, keeps Tab inside and returns focus
to the opener. Do not build a product-local overlay for a confirmation.
`sx.confirm()` of `yii2-sx` is still the native `window.confirm()` used by
controller actions; moving those callers is a separate step.

## Container blocking and loading

`sx.block(target, options)` and `new sx.classes.Blocker(target, options)` are
the single public contract for blocking a container, form or page. Keep the
returned instance and call `.unblock()`; call `.update(content, options)` when
the status changes during the same operation. The dependency-free runtime
belongs to the standard `skeeks/yii2-sx` `Custom` asset, while semantic theme
mapping belongs to `BackendBlockerAsset`. Do not add jQuery BlockUI, local
overlays or package-specific loading animations to standard Admin or UPA.

Supported options include `delay`, `minDuration`, `showSpinner`, `shimmer`,
`text`, the legacy `message` alias, `allowHtml`, `className`, `ariaLabel`,
`onBlock` and `onUnblock`. Calls on the same target are reference-counted, so
each successful `block()` requires a matching `unblock()`. Shared code owns
`aria-busy`, compact-container behavior, delayed display, minimum visible
duration and temporary-position restoration.

Backend action drawers use this blocker from insertion until the meaningful
iframe load. Ignore the initial `about:blank`, unblock on close and use
idempotent namespaced trigger bindings. The shared window stack must coalesce
near-simultaneous opens of the same URL. Guest/auth preloader markup may remain
structurally separate before the application runtime starts, but it consumes
the same variables, geometry, theme values and reduced-motion behavior.

Verify blocker changes on a compact control, a large container and a
full-page/auth flow, including natural Ajax/PJAX completion, repeated and
nested calls, both themes and reduced motion. The standard graph must not load
`jquery.blockUI`.

## Theme mode ownership

The reusable light/dark mode contract belongs to `skeeks/cms-backend`:

- `BackendThemeAsset` publishes the single shared `theme-mode.js`;
- `BackendThemeModeSwitcher` owns the semantic switcher markup;
- `@skeeks/cms/backend/views/layouts/_theme-mode-bootstrap` applies the
  persisted mode before stylesheet links are parsed, preventing a flash of the
  wrong theme;
- the document root exposes `data-sx-theme`, `data-sx-theme-mode`,
  `data-sx-theme-source` and `data-sx-theme-storage-key`.

Render the no-flash bootstrap inside `<head>` before `$this->head()` and before
any stylesheet links. A shell response must publish exactly one active
`theme-mode.js`. Do not add project or Unify copies of the switcher behavior.

The historical Unify `ThemeModeSwitcher` class and
`_theme-mode-bootstrap.php` view remain thin compatibility aliases only.
They must delegate to `cms-backend`; no new theme-mode code, tokens or markup
belongs in `cms-theme-unify-v2`. Unauthorized layouts follow the same rule and
receive the shared script through `BackendThemeAsset`.

When verifying persistence, switch both UPA and administration from the
stored mode to the opposite mode, reload, confirm
`data-sx-theme-source="user"`, then restore the user's original choice. Check
that the inline bootstrap appears before the first stylesheet and that both
responses contain one shared theme script.

## Third-party widgets inside the backend shell

Backend UI styles bare elements under `html[data-sx-theme]` (for example
`html[data-sx-theme] pre` in `cms-backend` `ui.css` is a generic code
surface). A widget that renders its own internal markup with such elements,
like CodeMirror rendering every editor line as a `pre`, is broken by these
rules. Do not add widget exceptions to the shared backend layer.

The widget package owns the integration: ship an asset bundle registered by
the widget itself, scope every rule to `html[data-sx-theme]` so non-backend
pages keep the stock look, restore the widget's own box model with a more
specific selector, and take colors from the `--sx-color-*` / `--sx-form-control-*`
variables so light and dark modes follow the shared switcher. Apply theme
colors only to the widget's default skin so explicitly selected widget themes
keep their palette. Reference implementation:
`skeeks/yii2-widget-codemirror` `CodemirrorBackendAsset`
(`assets/sx-codemirror.css`, release 1.0.6).

## Rich-text editors: `yii2-ckeditor` is removed

Owner decision of 2026-10-21: `skeeks/yii2-ckeditor` (CKEditor 4.4.7, 2015,
end of life, with known vulnerabilities in old CKEditor 4 releases, about
23 MB of assets and skins that ignore the backend light/dark theme) is
removed from the shared packages.

- Do not use `skeeks\yii2\ckeditor\CKEditorWidget`, and do not add
  `skeeks/yii2-ckeditor` to a package's requirements. The CMS wrapper
  `skeeks\cms\widgets\formInputs\ckeditor\Ckeditor` no longer exists; a
  project still referencing it fails with "class not found" — move that
  field to the shared widget (skeeks.com did so for its promotion reports).
- The replacement is the shared `skeeks/cms` field
  `RichTextInputWidget` with the same preset on the server
  (`RichTextBehavior` / `RichTextHtml::clean()`); its contract is in
  [rich-text-editor.md](rich-text-editor.md). Do not write another
  feature-owned editor; extend the shared one. A third-party editor would be
  a new dependency agreed with the owner. Never trust editor HTML: clean it
  on the server.
- Migrated on 2026-10-21: task description, CRM comments
  (form and editing), the letter form of `cms-communication`,
  `ComboTextInputWidget` everywhere (its visual mode is always the shared
  widget; sections, content elements, products, brands, deliveries, legal
  texts, content property values and the rest), storage file descriptions,
  FAQ answers, and in `cms-shop` the hidden site description, store and
  supplier descriptions (presets per field in
  [rich-text-editor.md](rich-text-editor.md)); dead imports and
  commented-out CKEditor code were removed from companies, contractors,
  projects, task schedules, cash boxes, store documents and product moves.
  Then removed: the wrapper `cms` `widgets/formInputs/ckeditor/`, the
  "visual editor" settings of `cms-backend-admin` `AdminSettingsComponent`
  (`ckeditor*` properties, `getCkeditorOptions()`; values already saved in
  `cms_component_settings` are harmless, settings load through
  `setAttributes()` and skip unknown keys), the `CKEditorFuncNum`
  file-browser callbacks (`GridView` select mode, `AdminStorageFilesController`,
  `admin-tools/select-file`), the CKEditor theme sync of `cms-activity.js`
  and the `skeeks/yii2-ckeditor` requirement of `skeeks/cms`. A project lock
  keeps the installed package until its next `composer update skeeks/cms`;
  Composer then removes it as unused. `cms-backend-admin` up to 2.1.1.10
  references `CKEditorPresets` in `AdminSettingsComponent` property defaults,
  so `skeeks/cms` requires `cms-backend-admin` `^2.1.1.11` (released
  2026-10-21 without those settings): never relax it while the old release
  could pair with a CMS that no longer installs CKEditor.
  `rg -i ckeditor` over the shared packages finds only changelogs.

## Manual controller-action links

`BackendModelAction` and the standard backend action widgets register their
own JavaScript assets. Client-facing Grid/List cells may hide
`ControllerActionsColumn` and manually emit a call such as:

```php
new sx.classes.backend.widgets.Action({...}).go();
```

`BackendGridModelAction` therefore owns and registers
`skeeks\cms\backend\widgets\assets\ControllerActionsWidgetAsset` for its
standard collection contract. Do not repeat this registration in every
project controller. A completely custom action/view outside
`BackendGridModelAction` must either register the bundle itself or use a
standard backend action presentation. Verify both the published
`controller-actions-widget.js` script and
`typeof sx.classes.backend.widgets.Action === "function"` before testing the
drawer click.

The `cms-job` JobButton follows this same contract for asynchronously resolved
run links. A consumer supplies a normal `url` fallback and an optional
`windowUrl` produced by `BackendUrlHelper::enableEmptyLayout()` and
`enableNoActions()`. The widget opens that URL through the standard Action,
preserves modified-click navigation, and registers ControllerActionsWidgetAsset
conditionally. Keep the active label in the button only; the supporting line
contains actual progress/message or a terminal outcome, not a duplicate label.

### A link «Исправить» from one action window to the form of another record

Verified 2026-12-14 in a browser on the skeeks.com Windows stand (the window
«Сформировать по шаблону» of a contract, `skeeks/cms`, step Д2-2б): a line
«чего не хватает» leads to the form of a contractor, of our requisites or of
the contract itself, the form is corrected and the list updates by itself.
Nothing of `cms-backend` was changed — the standard Action already gives
everything:

- The link keeps an ordinary `href` (a click with a modifier is the person's
  choice) and carries the window address in a data attribute:
  `BackendUrlHelper::createByParams($route)->enableEmptyLayout()` plus
  `enableNoActions()->enableNoModelActions()` for a form of a record (a
  section — a list, a card with its own buttons — keeps its actions). No
  `target="_blank"`.
- A delegated handler opens it:
  `new sx.classes.backend.widgets.Action({isOpenNewWindow: true, url, updateSuccessCallback: refresh})`.
  The window is a drawer over the current one (the stack lives in the main
  window; two nested drawers were verified with both forms working after).
- «Something was saved there» has two standard signals, use both.
  `updateSuccessCallback` is called when the window **closes** after a save;
  without it the Action reloads the opener. A form that stays open after
  «Сохранить» («✓ Сохранено») tells at once through the window event:
  `action.getWindow().on('model-update', refresh)` (and `model-create`). A
  window closed without a save calls neither. The Action passes the event on
  to its own opener, so the page under the first window is refreshed when
  that one closes.
- The refresh asks the same window again — `$.get(window.location.href)` —
  and replaces only the block that depends on the data. No endpoint is added,
  so there is no new place of output to guard: the action and its access are
  the ones the window was opened with. Keep the person's input (a chosen
  option); when the set of options itself changed, reload the window.
- A custom view of a hidden action registers
  `ControllerActionsWidgetAsset` itself (see above).
- A long form is opened at the input to correct with
  `skeeks\cms\helpers\FormFieldAnchor`: `anchor($model, $attribute)` gives
  `#<id of the input>` for the address, and a form that calls
  `FormFieldAnchor::register($view)` scrolls to that input and focuses it.
  The browser's own jump to an anchor does not hold in a backend form (the
  address carried the anchor, the scroll stayed 0) — hence the helper. A
  select replaced by a widget is hidden, so the helper scrolls to its
  `.form-group`.
- The link is given only to who may open the target — by the rules of the
  target (the permission of its controller and the access of its action);
  otherwise the line says who corrects it. A check requests every linked
  target as that employee: a link and a 403 behind it must not coexist.

## Collection density and hierarchy

### When to extend `cms-backend`

Do not extend the backend layer merely to make one screen shorter or to avoid a
small amount of local markup. Promote a UI primitive to `skeeks/cms-backend`
only when all of these conditions hold:

1. At least two independent controllers, packages, projects or cabinet types
   already need the same semantic element and its states. Prefer evidence from
   more than one owning package when the primitive crosses package boundaries.
2. The shared code contains only presentation mechanics: semantic markup,
   accessibility, image/fallback behavior, theme tokens and interaction
   states. Entity-specific routes, permissions, labels, relation selection and
   business rules remain in the consuming package.
3. The primitive composes existing backend contracts and tokens. Reuse an
   existing class or widget first; do not create a parallel component family.
4. Its CSS/JS can live in an already-required conditional or shared bundle.
   Adding a new global dependency requires a shell-wide reason and a measured
   payload check.
5. The public API is smaller and more stable than the duplicated implementations
   it replaces, and both image-present and fallback/empty states are verified in
   light and dark themes.

Keep a primitive local when its geometry, copy, data choice or behavior is
specific to one product screen, even if it visually resembles a backend
component. Start locally when reuse is only hypothetical; promote after a
second real consumer proves the common contract.

`BackendEntityMedia` is the verified collection-media example. It owns the
canonical circular image crop and the accent-colored semantic fallback icon.
Consumers decide which image relation and semantic icon apply, and wrap it in
their own `BackendEntityLink`. Do not move company/deal/payment relation logic
into that widget. This promotion is justified because company, user, deal,
payment, bill, contractor and document collections use the same media states
across `skeeks/cms` and `skeeks/cms-shop`, while the existing `BackendAsset`
already delivers the required collection CSS.

Keep the visual role of a cell distinct from its data type:

- the primary entity in a row may use the stronger collection title;
- related people, statuses and counters in ordinary administration grids are
  supporting information and must remain compact;
- customer-facing service grids opt into their own hierarchy explicitly with
  `presentation => 'client'` / `.sx-backend-grid--client`.

Do not make every `sx-preview-card__title` look like the row title. In the
default data-dense administration presentation, person previews inside a grid
use inherited table typography and normal weight. Scope this rule with
`.sx-backend-grid:not(.sx-backend-grid--client)` so that changing admin density
does not silently redesign cabinet collections.

When diagnosing an apparently oversized row, inspect the complete row before
reducing global padding. Long legacy entity markup can wrap because its
children no longer fit the available column width; relation-card typography
and row padding are separate causes and should be corrected independently.

## Performance guardrails

- Treat `skeeks/cms-backend/ASSET_BUDGET.md` as the measured request ceiling
  for the empty layout, Admin table/form/model card, UPA table and heavy file
  manager. A lower verified count becomes the new ceiling. A higher count must
  identify its conditional owner and prove the asset remains absent on pages
  that do not render that component; bundling unrelated files does not satisfy
  the budget.
- Any new global CSS/JS dependency needs an explicit shell-wide reason.
- Prefer one semantic primitive over project copies and per-controller inline
  CSS.
- Record raw and gzip deltas for a global asset change.
- Avoid automatic selector purging in shared packages without a safelist for
  installed modules and dynamic classes.
- Treat request count and font files as part of the budget, not only CSS
  bytes.
- Keep old AssetBundle class names as compatibility entry points when
  splitting internals.

The compact UPA shell is now the reference consumer. The next optimization
targets are remaining project CSS duplication, migration of the separate
legacy admin Fancybox boundary and gradual admin markup migration. `theme.css`
and `ui.css` are comparatively small and widely shared; do not prioritize
shaving them before screen-level and legacy-shell dependencies.

`client-portal.css` is not an administration stylesheet. During migration it
may contain project adjustments for the current cabinet, but its HTML hooks
must be semantic `sx-*` classes. `client-portal-theme.css` should primarily
assign shared `--sx-*` brand and geometry tokens; do not create a second
`--portal-*` token graph and then alias it back into `--sx-*`. Promote only a
confirmed semantic primitive already needed by both shells. Prefer reusing an
existing vendor primitive first: for example, a custom cabinet heading should
use `sx-collection-page-header` instead of copying its title and description
typography. If preserving the reference appearance requires a large selector
block, first identify the missing backend contract rather than duplicating the
whole shell in the project.

The 2026-07-30 post-Fontello request-count sample for user `1` was:

- `upa-home`: 14 CSS / 14 JS;
- populated `upa-support`: 26 CSS / 56 JS;
- populated `upa-sites`: 22 CSS / 52 JS;
- populated `upa-bill`: 26 CSS / 56 JS;
- legacy admin task and company collections: 30 CSS / 62 JS.

The large difference between the dashboard and collection pages remains
intentional widget ownership: grid, filter, Select2, sortable, IAS and PJAX
assets are registered only when their corresponding controls are rendered.

After removing the unused compact-portal brand stylesheet and splitting
empty-layout and profile-only rules into conditional assets, the rendered
client stylesheet matrix became:

- `upa-home`: 13 CSS;
- populated `upa-support`: 25 CSS;
- populated `upa-sites`: 21 CSS;
- populated `upa-bill`: 25 CSS.

Normal list routes load neither `client-portal-action.css` nor
`client-portal-profile.css`. Empty backend actions load the action asset,
while `/upa-personal/*` routes load the profile asset. Recheck this ownership
matrix in both light and dark modes whenever bundle dependencies or
route-level registration conditions change.

## Semantic shell icons

New shared backend chrome must render icons through
`skeeks\cms\backend\helpers\BackendIcon`. Use semantic registry names and
`currentColor`; do not add another icon font dependency. Controller action
descriptors can opt into this contract with `icon => 'svg:<name>'`.
`ControllerActionsWidget` keeps ordinary CSS class strings as the legacy
fallback. `BackendIcon::render()` throws on an unknown name, so another
package that names an icon added to the registry later (a tab of a core
section through `actionsMap`) checks `BackendIcon::supports('<name>')` and
keeps a CSS class for an older `cms-backend`.

The compact admin shell header, notifications, schedule controls, theme
switcher, breadcrumbs and menu chevrons use this SVG contract. CSS-only
chevrons are appropriate for pseudo-elements such as Bootstrap dropdown
arrows and collapsible fieldset indicators, because pseudo-elements cannot
contain inline SVG.

Keep the theme switcher track and thumb geometry independent from icon
geometry. The verified compact dimensions are a `64px × 34px` track with
`14px × 14px` sun and moon SVGs. Do not size the SVG itself to the active
thumb.

The legacy `UnifyAdminIconsAsset` and `UnifyAdminAsset` remain compatibility
entry points for old themes. They must not enter the compact
`BackendTheme`/`UnifyAdminCompactAppAsset` dependency graph.
