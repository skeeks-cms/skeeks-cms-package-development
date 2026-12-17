# Backend model controllers and collection UI

## Contents

- [Source of truth](#source-of-truth)
- [Implementation workflow](#implementation-workflow)
- [Validation in related forms](#validation-in-related-forms)
- [Index action settings](#index-action-settings)
- [Presentation modes](#presentation-modes)
- [Page header and actions](#page-header-and-actions)
- [Empty and no-results states](#empty-and-no-results-states)
- [Adaptive filters](#adaptive-filters)
- [Grid renderer](#grid-renderer)
- [Bulk actions and iframe mass editing](#bulk-actions-and-iframe-mass-editing)
- [List/items renderer](#listitems-renderer)
- [Theme contract](#theme-contract)
- [Model cards and entity links](#model-cards-and-entity-links)
- [Verification matrix](#verification-matrix)

## Source of truth

Inspect the installed package code before relying on this reference:

- `skeeks/cms-backend/src/controllers/BackendModelStandartController.php`;
- `skeeks/cms-backend/src/actions/BackendGridModelAction.php`;
- `skeeks/cms-backend/src/actions/BackendGridModelRelatedAction.php`;
- `skeeks/cms-backend/src/actions/BackendModelMultiWindowAction.php`;
- `skeeks/cms-backend/src/actions/assets/BackendGridModelMultiActionAsset.php`;
- `skeeks/cms-backend/src/actions/assets/BackendModelMultiWindowActionAsset.php`;
- `skeeks/cms-backend/src/widgets/GridViewWidget.php`;
- `skeeks/cms-backend/src/widgets/ListViewWidget.php`;
- `skeeks/cms-backend/src/widgets/EmptyStateWidget.php`;
- `skeeks/cms-backend/src/widgets/BackendModelHeader.php`;
- `skeeks/cms-backend/src/grid/BackendEntityLinkColumn.php`;
- `skeeks/cms-backend/src/grid/DefaultActionColumn.php`;
- `skeeks/cms-backend/src/assets/BackendUiAsset.php`;
- `skeeks/cms-backend/src/assets/src/theme.css`;
- `skeeks/cms-backend/src/assets/src/backend.css`.

Use `ast-index` first for symbols and usages. Treat this document as the
intended contract, but let current executable code win when they differ.

`BackendModelStandartController` registers `index`, `create`, `update`,
`delete` and `delete-multi`. Configure the collection page under
`actions()['index']`; do not duplicate CRUD plumbing in each cabinet.

For a custom destructive model operation that needs its own callback, use
`BackendModelDeleteAction` instead of a generic `BackendModelAction`. The
delete action owns the complete confirmation contract: AJAX transport, POST
method and server-side verb filtering. Setting only `method => 'post'` on a
generic action changes the method only after `request => 'ajax'` is also set;
without that transport flag the client follows the URL as a normal GET.

## Implementation workflow

1. Inspect the controller action set, permissions, opening behavior and current
   `grid` and `filters` callbacks.
2. Preserve `legacy` presentation unless the controller explicitly opts in.
3. Reuse standard backend actions through `backendAction`; do not reconstruct
   modal, drawer, page or new-window JavaScript by hand.
4. Keep collection state independent of the renderer. A table and a div/items
   list must share page header, filters, empty state and no-results behavior.
5. Put reusable markup, JS and geometry in `skeeks/cms-backend`. Expose colors,
   surfaces, borders, radii and shadows as semantic CSS variables.
6. Keep project CSS focused on variable values and exceptional project layout.
7. Verify empty, small, large and filtered collections with regular and manager
   users. Verify a multi-action admin controller separately.

When a controller is moved from an application into a reusable package, keep
only a thin inheritance wrapper at the old application route when compatibility
is required. The package controller must resolve custom views and assets through
package aliases (normally by overriding `getViewPath()`; use an action-level
view option only when that action class explicitly supports it). Inherited actions
must never derive those resources from the wrapper's application namespace.
Point new menus and links at the package route, and test both routes until the
compatibility wrapper can be removed.

## Models scoped by site

`TBackendModelController::getModel()` loads the record of `?pk=` with
`$modelClass::find()->andWhere([...])` and calls `->cmsSite()` on that query
whenever the model has a `cms_site_id` attribute. A package model on plain
`yii\db\ActiveRecord` therefore fails on every model action (update, a custom
`BackendModelAction`, delete) with «Calling unknown method
ActiveQuery::cmsSite()». Give such a model
`find()` returning `skeeks\cms\query\CmsActiveQuery` (it adds no default
conditions); the action then also finds only records of the current site.
Verified 2026-12-17 with `skeeks/cms-ceramic3d` `Ceramic3dProject`.

Text above or below a collection: the index action's `on beforeRender`
content is printed above the grid, `on afterRender` below it (the event's
`content` is the extra HTML, not the whole page).

## Validation in related forms

For a composite Yii `unique` constraint, attach the validator to the visible
editable attribute and put the full ownership/value pair in `targetAttribute`.
Attaching it to both attributes can put the first error on a hidden parent ID;
with `skipOnError`, the visible field then receives no error. Use a clear
domain-specific message on that field. Normalize phone/email values before the
uniqueness validator so formatted input is checked against the saved value.
Keep the actual parent attribute in the related form rather than a copied ID
from another model. Verify duplicate creation, alternate formatting, editing
the same record, changing into a duplicate and the standard ActiveForm error
response. `cms/tests/company-phone-validation.php` exercises this contract.

`ActiveFormAjaxBackend` owns the default submit-error feedback for standard
backend AJAX forms. Its callback displays deduplicated `data.validation`
messages, then falls back to `response.message`, then to actionable generic
save-failure text. Render these messages as text, never server-provided HTML;
use `role="alert"` and `--sx-form-error-color` for accessible theme-aware
feedback. Preserve custom `clientCallback` overrides and normal Yii field/error
summary updates. `cms-backend/tests/form-submit-errors.cjs` executes the actual
default callback against validation, hidden-field, server and empty responses.

`SelectField` (select2) drops the label of an item with the empty key: an
option `'' => 'Только мне'` renders as a blank choice and a null attribute
shows an empty field. When "nothing" is a meaningful choice, give it an
explicit key through a virtual attribute (getter/setter plus a `safe` rule)
that maps it to null, and put the related validation error on that
attribute. Verified 2026-10-22: `cms-communication` `CmsCommTemplate::$scope`
(`SCOPE_OWN` ↔ `cms_comm_account_id = null`).

`NumberField` (`skeeks/yii2-form`) renders `<input type="number">` with
`step = 1` by default, so the browser refuses `4373,99` («Ближайшие: 4373 и
4374») before the server sees it. Give every money field `'step' => 0.01`
(or `step="any"` in raw inputs); keep the default only for integers
(priorities, counts). A number input submits a dot whatever the locale; for
amounts that also arrive from the API or text inputs, normalize the comma and
digit-group spaces in a `filter` rule before `number`, as
`cms-shop` `ShopPayment::amount` does (verified 2026-12-04).

## Single-record domain operation forms

When an operation on one record needs its own input (for example "the call
failed: when to call back"), register a hidden `BackendModelUpdateAction`
instead of a custom modal or endpoint. In `on initFormModels` replace
`formModels` with the domain form model only, so unrelated record fields
cannot block the operation; return dotted field keys such as
`'noAnswer.next'` from the `fields` callback. In `on beforeSave` set
`isSaveFormModels = false` and call the domain service that performs all
writes in one transaction. The standard AJAX submit, validation display,
success toast and window close/reload then stay on the shared contract.
Open the action from the card with `BackendUrlHelper::enableEmptyLayout()`
and `enableNoActions()` through `sx.classes.backend.widgets.Action`.

The AJAX branch does not catch exceptions from `beforeSave`: put every user
error into form validation and leave the service exceptions for genuine
failures. A conditional rule with `when` must also declare `whenClient`;
otherwise Yii client validation applies the rule unconditionally and blocks
the first submit with a false error. Field hints are rendered as HTML, so
encode record values placed in a `hint`. `skeeks/cms`
`AdminCmsLeadController` `no-answer` is the reference implementation.

## Index action settings

Configure these custom `BackendGridModelAction` properties:

| Setting | Default | Purpose |
| --- | --- | --- |
| `presentationMode` | `legacy` | Select legacy, page, tabs or automatic presentation |
| `navigationActionIds` | `null` | Preserve, hide or restrict upper controller actions |
| `pageHeader` | `null` | Configure H1, description, icon and right-side actions |
| `emptyState` | rich default | Present an empty collection |
| `noResultsState` | rich default | Present an empty filtered result |
| `hideFiltersOnSmallLists` | `true` | Hide unnecessary filters for regular users |
| `smallListLimit` | `5` | Define the small-collection threshold |
| `alwaysShowFiltersForManagers` | `true` | Preserve tools for showing managers |
| `grid` | GridView config | Configure the renderer and data provider |
| `filters` | FiltersWidget config | Configure search and structured filters |
| `isStandartAjaxPager` | `true` | Enable the historical table AJAX pager |

Inherited backend-action settings include `name`, `icon`, `priority`,
`isVisible`, `accessCallback`, `permissionName`, `generateAccess`,
`isOpenNewWindow`, `isDisplayBackendShowings`, `backendShowingKey`,
`backendShowingParam`, `configKey`, `callback`, `defaultView` and `size`.

A menu item (`BackendMenuItem`, an entry of `config/admin/menu.php` or a
package `backendAdmin.menu.data`) shows a counter next to its label with
`badge` — an int or a callable returning one, computed only when the item is
rendered (0 shows nothing, more than 99 shows «99+»). Pair it with
`accessCallback` for who sees the item; the core «Запросы доступа» counts the
pending requests the user decides (`crm-access-levels.md`). Verified
2026-10-28.

### A section open to every employee

`permissionName = null` does not open a controller: `BackendController::init()`
replaces null with the route (`uniqueId`), and `THasPermissions` creates that
permission on the first check and grants it to the admin and root roles only;
other employees get 403. Require only the common administration permission
— `permissionNames = [CmsManager::PERMISSION_ADMIN_ACCESS => 'Доступ к
системе администрирования']` (plus `generateAccessActions = false`) — and
filter the data itself, as `cms-communication` `AdminCmsCommMessageController`
does with `forManager()`. Never an empty list: `THasPermissions::getIsAllow()`
then checks nothing, so a guest passes the access behavior and the admin
layer fails on the missing identity (HTTP 500 instead of the login redirect),
and a signed-in user without administration access is let in as well.
Verified 2026-10-22: with the admin permission a guest gets the standard
302 to `admin/admin-auth`, an employee without the admin role opens the
section.

### `accessCallback` replaces the default check

`BackendMenuItem::getIsAllow()` returns only the result of a callable
`accessCallback`; the default `_isAllow()` (controller permission, the action's
own model checks) is then not called. To narrow an action — hide it for one
kind of record, for example — without losing the default check, call the
default from the callback with the action as `$this`:

```php
'accessCallback' => function ($action) {
    if ($this->model instanceof Site && $this->model->isQuick) { return false; }
    return (function () { return $this->_isAllow(); })->call($action);
},
```

A closed action disappears from the tabs and its direct URL answers 403.
Inside callbacks reach the record through a type check (`instanceof`), not a
bare property: access tests run controllers with model doubles. Verified
consumer: `cms-hosting` `AdminVpsSiteController::unlessQuick()` (Cron closed
for quick sites, 2026-12-15).

### Record access with `generateAccessActions = false`

With generated action permissions off, an action without its own
`accessCallback` is allowed to anyone who has the controller permission. The
inherited `delete` and `delete-multi` (whose default callbacks return true in
this mode) and hidden model actions (`isVisible => false`) are no exception.
Give each of them the same per-record check as `view`/`update`; for
`delete-multi` keep the section check in `accessCallback` and the record check
in `eachAccessCallback` (a denied record is reported "Нет доступа" and
skipped). An entity link (`BackendEntityLink`) runs the first allowed action of
a record, so a forgotten guard turns a link to an inaccessible record into
"Удалить". Verified consumer: `AdminCmsCompanyController` (`delete`,
`delete-multi`, `add-contractor`, `add-user`, `add-log` require
`cms/admin-company/manage` with the model); `AdminCmsLeadController` guards
`delete` and removes `delete-multi`.

A chat section can guard every model action at once: in `beforeAction()`,
after the parent, throw `NotFoundHttpException` when the loaded model is not
readable (`cms-communication` `AdminCmsCommChatController` with
`ChatAccess::canRead()`, verified 2026-10-24), and remove `create`, `update`,
`delete` and `index` from `actions()` when records come only from outside.

### Models of a controller and `cmsSite()`

`BackendModelController::getModel()` filters a model with a `cms_site_id`
column by `->cmsSite()`, so the model's `find()` must return
`skeeks\cms\query\CmsActiveQuery`. A plain `yii\db\ActiveQuery` fails with
"Calling unknown method cmsSite()" on every model action (verified with
`CmsCommConversation`, 2026-10-24).

### Extending another section's controller

A section built on another controller (bots on mail connections:
`AdminCmsCommBotController extends AdminCmsCommConnectionController`) must
not pass lists through `ArrayHelper::merge()` over the parent's `actions()`:
numeric arrays are appended, so a callback `[$this, 'check']` becomes a
four-element array (the action silently looks for a view file and fails) and
`visibleColumns` doubles. Merge the maps, then assign callbacks and column
lists explicitly. Override the parent's field hints in `updateFields()` when
the meaning of a field changes (verified 2026-10-24).

## Presentation modes

Use one of:

- `legacy`: preserve the historical action navigation; this is the safe
  default for existing administration;
- `page`: render a page header, hide upper action navigation and move `create`
  into the header by default;
- `tabs`: keep visible controller actions as section navigation;
- `auto`: choose `page` for an `index`/`create` controller and `tabs` when
  other visible actions such as calendar or report exist.

```php
'index' => [
    'presentationMode' => 'auto',
],
```

Override navigation explicitly when automatic behavior is unsuitable:

```php
'navigationActionIds' => false,

'navigationActionIds' => [
    'index',
    'calendar',
    'report',
],
```

`null` preserves mode-driven behavior, `false` hides navigation, and an array
keeps only the listed action IDs.

## Page header and actions

Supported `pageHeader` keys:

- `title`: H1; falls back to the controller or action name;
- `description`: supporting copy;
- `icon`: Font Awesome class;
- `options`: HTML attributes for the header;
- `action`: legacy single-action form;
- `actions`: ordered action list.

Set `pageHeader` to `false` to disable it. In `page` mode, omitting both
`action` and `actions` automatically uses visible `create`. Set `actions` to
`false` to render no header actions.

```php
'pageHeader' => [
    'title' => 'Задачи и поддержка',
    'description' => 'Следите за задачами и общайтесь с командой.',
    'actions' => [
        [
            'backendAction' => 'create',
            'label' => 'Новая задача',
        ],
        [
            'backendAction' => 'report',
            'label' => 'Отчёт',
            'variant' => 'secondary',
        ],
    ],
],
```

An action supports:

- `backendAction`: standard controller action ID;
- `label`, `icon`, `url`;
- `variant`: built-in `primary` or `secondary`;
- `options`: HTML link attributes.

Prefer `backendAction` over a manual URL. It preserves visibility, URL,
`isOpenNewWindow` and the standard `sx.classes.backend.widgets.Action`
opening behavior. A string entry such as `'create'` is shorthand for
`['backendAction' => 'create']`.

When «create» of a section is not a model form (a queued operation with its
own page), keep it the controller's standard `create` action: a
`BackendAction` with `isOpenNewWindow => true`, `accessCallback` and a
callback that redirects to the operation page, copying the backend window
parameter `BackendUrlHelper::BACKEND_PARAM_NAME` (`_sxb`) from the request.
The section tab and `backendAction` then open it in the shared drawer. The
target page must keep `_sxb` in every form action, redirect and internal link,
otherwise the next request leaves the drawer layout. Do not add a manual page
header button with a plain URL for it. Verified consumer: `cms-hosting`
«Создать сайт» (`AdminVpsSiteController::create`,
`AdminSiteProvisionController::windowUrl()`).

The shared `BackendSectionHeader` renders the page title, description and
actions. Prefer semantic `BackendIcon` names while preserving legacy icon-class
compatibility. The first resolved action is primary and later actions are
secondary unless their variant is explicit. Referencing an action through
`backendAction` must preserve that action's visibility, access and standard
controller-action interaction contract.

## Empty and no-results states

`emptyState` applies when the unfiltered collection has no records.
`noResultsState` applies when active filters produce no records.

Both accept:

- `title`, `description`, `icon`;
- `options`: state container attributes;
- `action`: `label`, `url`, `icon`, `variant`, `options` and
  `backendAction`.

```php
'emptyState' => [
    'title' => 'Задач пока нет',
    'description' => 'Опишите вопрос или создайте первую задачу.',
    'icon' => 'far fa-comment-dots',
    'action' => [
        'backendAction' => 'create',
        'label' => 'Создать задачу',
    ],
],
'noResultsState' => [
    'title' => 'Задачи не найдены',
    'description' => 'Измените запрос или выбранные фильтры.',
    'icon' => 'fa fa-search',
],
```

When `emptyState.action` is omitted, visible `create` is used automatically.
Set a state to `false` to use the renderer's historical empty output.

Resolve `backendAction` from the controller-owned action instance before
falling back to `createAction()`. A related collection may enrich that live
action with parent model parameters at runtime. Recreating it for a page
header or empty-state CTA drops those parameters and makes two visually
identical actions behave differently. The header action and the empty-state
CTA must therefore share the same resolved URL, access, window mode and
`ControllerActionsWidget` payload.

## Adaptive filters

The default policy is:

- show filters when an active filter is present;
- show filters when the total collection exceeds `smallListLimit`;
- hide filters for a regular user when the collection is small;
- always show filters to users who can manage backend showings when
  `alwaysShowFiltersForManagers` is enabled.

Use:

```php
'hideFiltersOnSmallLists' => true,
'smallListLimit' => 5,
'alwaysShowFiltersForManagers' => true,
```

Set `hideFiltersOnSmallLists` to `false` to always show configured filters.
Set `filters` to `false` to disable them completely.

Common `filters` keys include `class`, `visibleFilters`, `isOpened`,
`filtersModel`, `activeForm` and `configBehaviorData`.
`filtersModel` commonly contains `formName`, `rules`, `attributeDefines` and
`fields`. Keep query mutation in each field's `on apply` callback or the
renderer/data-provider initialization callback.


For saved representations on a standard index action, leave `backendShowings`
unset or set it to `null`: BackendAction loads the available site/user records.
`false` disables them; `true` is not a replacement for the iterable list.
Creation controls still follow `canManageBackendShowings` and action permissions.
Saved widget settings are addressed by both `configClassName` and `configKey`.
`ConfigBehavior` defaults `configClassName` to the concrete owner class, so
replacing a configured widget with a subclass silently stops loading the base
class's saved filters and values. Preserve the original class through
`configBehaviorData.configClassName` before the init event loads settings.
If the subclass has already saved settings under its own class, keep a fallback
for those records and pass the selected class in the editing configuration too.
Verify actual persisted filter values, not only the visible filter controls.
For a 0/1 activity filter, explicitly configure BoolField with an empty/all choice
and preserve zero in its apply callback: a truthiness check would discard “No”.
Keep the SQL column qualified and retain the grid's site/domain scope.
For opt-in custom filters, declare their labels explicitly in
`filtersModel.attributeLabels`, even when each field already has a `label`.
`QueryFiltersWidget::_applyFilters()` removes hidden builder fields before
`getEditData()` exports `filtersModel->attributeLabels()` as `availableColumns`.
Labels inferred only from field definitions therefore disappear from the settings
picker when those filters are hidden. Explicit model labels survive this step.
Verify the settings metadata after applying visibility, not just the field callback.

`QueryFiltersWidget` auto-generates a field for every integer column. For a
`<name>_id` column whose model has the matching relation (`promo_project_id` →
`getPromoProject()`), that generated field is a `NumberFilterField` with
`isAllowChangeMode => false` and a nested AJAX selector. A custom field under the
same key is merged into it, not substituted: declaring `'class' =>
SelectField::class` keeps `isAllowChangeMode` and the index fails with
`UnknownPropertyException` on `AdminSelectField`. Give such a custom filter a
non-column key (for example `project`) and qualify the column in its `on apply`
callback, or configure it as a `NumberFilterField`. Keys whose relation name does
not match (`hosting_dns_cluster_id` with `getDnsCluster()`) are not affected.

## Grid renderer

The default renderer is `GridViewWidget`. Important settings include:

- `dataProvider`, `modelClassName`;
- `presentation`: set `client` for a customer-oriented table while retaining
  GridView semantics and behavior;
- `columns`, `visibleColumns`, `autoColumns`, `disableAutoColumns`;
- `columnConfigCallback`;
- `defaultOrder`, `sortAttributes`;
- `defaultPageSize`, `pageParam`, `pageSizeParam`,
  `pageSizeLimitMin`, `pageSizeLimitMax`;
- `tableOptions`, `rowOptions`, `options`, `layout`, `pager`, `summary`,
  `showHeader`, `emptyText`;
- `configBehaviorData`, `contextData`;
- `exportParam`, `exportFileName`;
- `beforeTableLeft`, `beforeTableRight`, `afterTableLeft`,
  `afterTableRight`;
- `collectionToolbarLeft`, `collectionToolbarRight`;
- `emptyState`;
- normal `yii\grid\GridView` properties and events.

Use `on init` when the controller must constrain or extend the generated query:

```php
'grid' => [
    'on init' => function (\yii\base\Event $event) {
        $query = $event->sender->dataProvider->query;
        $query->andWhere(['cms_site_id' => $this->cmsSite->id]);
    },
    'defaultPageSize' => 20,
    'defaultOrder' => ['created_at' => SORT_DESC],
],
```

Do not move table-only columns, exports or bulk-selection controls into the
shared collection-state API.

Keep one SQL row per primary entity before applying a collection's LIMIT and
OFFSET. ActiveRecord's deduplication after a has-many JOIN does not repair the
data provider count or fill shortened pages. A membership-only filter should
use IN/EXISTS against the related table, and an empty filter must not add that
join. When joining child matches to their parent, make the parent-key projection
unique first. Audit neighboring has-many filters and preserve existing grouping,
computed price/quantity columns, HAVING conditions and sorting; a blanket
DISTINCT/GROUP BY is not a substitute for understanding these query contracts.
Verify both the provider total and the concatenated IDs of every page against
an independent unique-entity query, including overlapping multi-select values.

For customer services and tasks, prefer a real Grid when records have stable
comparable fields. Set `presentation => 'client'` and build the first column
with `sx-collection-cell--entity`, a shared `__media` marker and stacked
primary/secondary copy. Compact metric cells use
`sx-collection-cell--metric`; when `showHeader` is false, each metric must
carry its own short secondary label. This keeps the row understandable
without making it look like a dense administration table.

If a route previously stored a materially different Grid configuration,
version the action `configKey` rather than deleting saved
`BackendShowing` records. This gives the new presentation safe defaults while
still allowing showing managers to customize and save it.

## Bulk actions and iframe mass editing

Treat mass editing as a standard backend action, not as page-specific
JavaScript. The default decision is:

- no input is required: execute `BackendModelMultiAction` immediately;
- the operator must choose values: open `BackendModelMultiWindowAction` in the
  standard backend iframe;
- an old screen already uses `BackendModelMultiDialogEditAction`: preserve it
  only until that screen is migrated.

Do not build a new Bootstrap modal, pre-render a hidden form into the index
page or create a custom iframe opener. The standard action keeps selection,
permissions, validation, theme, close/reload behavior and future cabinet
changes on one contract.

`BackendModelMultiWindowAction` is the canonical parameterized workflow:

1. the grid posts selected primary keys to the action;
2. the server stores them in its cache under a short-lived, user-bound opaque
   token;
3. the grid opens the token URL through the standard `BackendAction` iframe;
4. `ActiveFormAjaxBackend` validates one form model;
5. the action resolves the selected records again, checks per-record access
   and applies the update in a transaction by default;
6. the normal `model-update` event closes or keeps the iframe open according
   to the pressed standard button and reloads the owning grid.

### Implementation checklist

1. Register the action in the controller's model multi-action set with a clear
   user label, normally `Редактирование`, and use
   `BackendModelMultiWindowAction::class`.
2. Create a small domain form model. Normalize empty strings to `null`, make
   unchanged fields optional, reject a request with no changes, and validate
   every selected relation through its scoped query.
3. Return the action fields from a controller callback. Reuse the same widgets
   and relation rules as the single-record edit form where practical; do not
   copy an entire update form with fields that cannot be changed safely in
   bulk.
4. Scope the selected records with `modelsQueryCallback`, check each record
   with `eachAccessCallback`, then mutate it in `applyCallback` and return
   exactly `true`.
5. Keep `useTransaction` enabled unless the operation has explicitly designed
   non-transactional side effects.
6. For a related grid, prefill company, client, project or another parent from
   the propagated request context, but validate it again and keep the control
   editable.
7. Let the standard action emit `model-update`; do not manually close the
   iframe or reload the grid from domain JavaScript.
8. Verify the action from the general collection and from every supported
   parent context, with one and many selected records, invalid input, denied
   records, an expired token, light theme and dark theme.

Keep its client runtime conditional. `BackendGridModelActionAsset` owns only
the collection/filter code needed by an ordinary grid. The grid registers
`BackendGridModelMultiActionAsset` only after it has confirmed a non-empty
`modelMultiActions` set, and each `BackendModelMultiWindowAction` registers its
own `BackendModelMultiWindowActionAsset`. Do not add a specialized multi-action
script or the legacy `GridViewStandartAsset` back to the unconditional grid
asset dependencies.

The token keeps large ID lists out of the URL and out of hidden form fields.
It is bound to the current user and action and expires after 15 minutes by
default. Never replace it with a comma-separated GET parameter. Configure
`modelsQueryCallback` whenever the collection has a visibility scope; the
action must resolve records through the same scope instead of trusting posted
IDs.

Keep domain validation in a small form model owned by the domain package. The
generic backend action should not know that a project belongs to a company or
that assigning a company clears a direct client relation. For a general bulk
edit form, make every editable attribute optional and treat an empty value as
"keep the current value". Reject a completely empty form, and apply only
attributes whose values were explicitly supplied. This prevents a form used
for changing an executor from accidentally clearing relations or durations.

Distinguish "leave unchanged" from "clear the current value" explicitly. If
the product requires clearing a field in bulk, add a separate boolean/mode or
an explicit sentinel choice; do not overload an empty selector because empty
already means that the attribute is not part of this update.

```php
'edit-multi' => [
    'class' => BackendModelMultiWindowAction::class,
    'name' => 'Редактирование',
    'buttons' => ['save'],
    'formModel' => TaskBulkEditForm::class,
    'fields' => [$this, 'bulkEditFields'],
    'modelsQueryCallback' => function (ActiveQuery $query) {
        $query->forManager();
        return $query;
    },
    'eachAccessCallback' => function (Task $task) {
        return Yii::$app->user->can('task/manage', ['model' => $task]);
    },
    'applyCallback' => function (
        Task $task,
        TaskBulkEditForm $form
    ) {
        if ($form->executor_id !== null) {
            $task->executor_id = $form->executor_id;
        }
        if ($form->company_id !== null) {
            $task->company_id = $form->company_id;
            $task->project_id = $form->project_id ?: null;
        }
        return $task->save();
    },
],
```

The `applyCallback` must return exactly `true`. Throw a descriptive exception
when a model cannot be saved so the whole default transaction rolls back.
Disable `useTransaction` only for an operation whose external side effects
cannot participate in a database transaction and whose partial-result policy
is explicitly designed and communicated.

A related collection may prefill a known parent relation.
`BackendGridModelRelatedAction` passes its bound `relation` values to every
`BackendModelMultiWindowAction` by default. The domain form initializes itself
from those GET values. Validate every parent through the same scoped query used
by its selector; never trust the URL merely because the collection was opened
from a parent card. Set `passRelationContextToMultiWindowActions` to `false`
only when a related collection intentionally must not expose its parent context.
`BackendModelMultiWindowAction` merges the preparation request query into its
configured URL before it adds the selection token, so the iframe and its Ajax
requests retain company, client, project or another domain relation. Keep
relation controls editable so the operator may deliberately switch away from
the prefilled parent.

`BackendGridModelRelatedAction` creates the related controller inside the
parent controller's request. At that point the request `pk` still identifies
the parent model. A related controller that overrides `getModel()` must resolve
that `pk` only when it is the application's current controller; otherwise it
must leave its model unset while its index actions are being initialized.

Access control has three layers and none is optional for scoped data:

- action-level visibility/access decides whether the control is offered;
- `modelsQueryCallback` prevents posted primary keys from escaping the current
  manager/site/domain scope;
- `eachAccessCallback` checks the concrete permission for every resolved
  record before the transaction starts.

Never trust the IDs posted by the grid, cached in the selection token or
received in the parent context without resolving them through these scopes.

## List/items renderer

Select the div/items renderer explicitly:

```php
use skeeks\cms\backend\widgets\ListViewWidget;

'grid' => [
    'class' => ListViewWidget::class,
    'itemView' => function ($model, $key, $index, $widget) {
        return $this->renderPartial('_item', ['model' => $model]);
    },
    'itemOptions' => ['class' => 'my-list-item'],
    'defaultPageSize' => 20,
    'defaultOrder' => ['created_at' => SORT_DESC],
],
```

Supported collection settings include `modelClassName`, `dataProvider`,
`itemView`, `itemOptions`, `viewParams`, `separator`, `layout`, `options`,
`pager`, `summary`, `sorter`, pagination settings, `defaultOrder`,
`sortAttributes`, `collectionToolbarLeft`, `collectionToolbarRight` and
`emptyState`.

The action must not inject table columns, CSV export, fullscreen controls or
bulk-selection UI into `ListViewWidget`. Filters, page header and collection
states remain shared.

Both renderers produce `sx-collection-toolbar`, `sx-collection-body` and
`sx-collection-footer`. The footer owns pager, per-page selector and summary;
do not replace the default layout merely to rearrange those three elements.
`ListViewWidget::dataProvider` may be a provider instance or a callable that
receives the initialized widget and returns one. A callable `itemOptions` must
also remain intact: the widget resolves it first and then appends
`sx-collection-item` and `sx-list-item`.

For a rich empty state, the List renderer keeps its structural body but hides
the toolbar and footer. Verify the footer is actually `display: none` and has
zero height; the static footer wrapper may still be present in the DOM.
Legacy Grid classes remain alongside the semantic classes for compatibility.
Both renderers also guarantee `sx-collection-item` on every row/item without
discarding array or callback options configured by the controller. Use
`sx-collection-item--interactive`, `--selected`, `--disabled`, `--success`,
`--warning`, `--danger` and `--info` for explicit presentation states.
`sx-active`, `aria-selected` and `aria-disabled` remain supported compatibility
or accessibility inputs. Shared metadata/action slots are
`sx-collection-item__relations`, `__date`, `__actions` and `__action`.

## Theme contract

Treat `--sx-collection-row-*` as the canonical collection-row token family.
Historical `--sx-collection-item-*`, list and backend-grid row variables may
point one-way to it during migration; canonical collection and shell CSS must
not route back through those aliases. Primary entities remain neutral,
supporting copy uses secondary/subtle roles, money uses
`sx-collection-cell__amount`, state uses semantic status/text roles and linked
records use `sx-preview-card__related`. Use `sx-preview-card-column` when a
compact relation column needs stable width instead of inline cell geometry.

Own the reusable UI contract in `skeeks/cms-backend`:

- `BackendUiAsset` provides neutral semantic tokens and shared button, disabled
  action, surface, status-alert, bare code-block, form-shell, standalone
  `.form-control`, fieldset and legacy neutral-background helper rules;
- `BackendFormAsset` depends on `BackendUiAsset` and owns reusable form,
  validation and composite-control presentation;
- legacy `AdminFormAsset` also depends on `BackendUiAsset` and adapts
  `sx-form-admin` validation, required markers, hints and field hover to the
  same semantic contract;
- `BackendUiAsset` also owns neutral Bootstrap dropdown/modal surfaces and
  overlay tokens, action popovers and date/time picker surfaces;
- `BackendAsset` provides backend collection, grid, list, shared pagination,
  filter and context menu presentation;
- `EmptyStateWidget` is the shared empty presentation for ordinary backend
  pages and collections. It registers `BackendUiAsset` itself and exposes the
  generic `.sx-empty-state` contract while preserving
  `.sx-collection-empty-state` and `.sx-grid-empty-state` aliases;
- `GridViewWidget` registers `BackendAsset` itself so direct widget usage has
  the same contract as `BackendGridModelAction`;
- `BackendAsset` depends on the base `GridViewAsset`. This order is important:
  historical `grid.css` contains fixed white surfaces and must load before the
  theme-aware backend overrides.

Do not move backend component geometry into an application theme. A theme such
as `cms-theme-unify-v2` may provide palette values, a layout adapter and the
theme switcher, but must not become the owner of grid, list, filter or empty
state component rules. Conversely, shell-only elements such as the Unify
header, sidebar and quick-access edge/panel remain owned by that application
theme and consume the same semantic palette.

A site project must not mirror those shared component or Unify shell rules in
its late application stylesheet. It may assign brand and shell values through
root variables and keep exceptional project-only geometry. Even permanent
dark-header contrast, popup shadows, drawer shadows and backdrop colors should
be named variables rather than fixed values repeated in selectors.

The historical `.sx-block` and `.sx-panel` classes are conditional deprecated
compatibility contracts, not project helpers. Preserve them only in old package views. New or
deliberately migrated views use `BackendSurfaceWidget`, or direct
`.sx-surface` markup for low-level compositions such as metrics and tables.
Do not keep a late project `.sx-block`/`.sx-panel` shadow or radius.

Compact model-card matrices whose columns have equal roles use
`.sx-data-table-wrapper` and `table.sx-data-table`. This is distinct from the
vertical key/value `.sx-detail-view` contract and from collection/grid tables.
`BackendUiAsset` maps its header, values, borders, links and empty values to
the existing `--sx-detail-view-*` token family. Adjacent fact or description
blocks use `.sx-detail-section` and `.sx-detail-section__title`; meaningful
success state uses `--success`. Do not keep copied view-local `.sx-table`,
`.sx-info-block`, fixed `white`/`#f9f9f9` rules or inline `silver` empty
values. The product price/store/supplier card is the verified reference
consumer in both themes.

Legacy package views may continue to emit `.sx-bg-primary`,
`.sx-bg-secondary` and `.sx-bg-gray-light`. Their neutral background belongs
to `BackendUiAsset` and resolves through `--sx-color-surface-muted`. A layout
whose historical stylesheet loads later may reassert that mapping in its final
semantic adapter, but a site project must not define fixed light values for
those helpers. The `body.sx-empty` page-shell background is layout-specific:
Unify maps it to `--sx-color-canvas`; it is distinct from the reusable
`.sx-empty-state` component.

The historical `.sx-form-fieldset` markup is also a shared compatibility
component. `BackendUiAsset` owns its surface, border, radius, shadow, title and
content palette through `--sx-form-section-*`. `BackendFormAsset` and
`FieldSetAsset` keep only form-specific spacing, collapse behavior and toggle
icons. Do not retain fixed light fieldset shadows, title colors or text shadows
in Unify or project CSS.

`BlockTitleWidget` and the shared `_model_header` are legacy package
components, not layout-theme fragments. Their headings, back link, media,
metadata and semantic success/danger indicators consume the main
`--sx-color-*` and `--sx-form-section-*` families. Keep their structural hooks
in shared vendor code and do not restore inline gray, silver, red or green
colors.

Custom `_model_header.php` views must reuse the shared
`.sx-model-header`, `.sx-model-header__meta` and
`.sx-model-header__actions` hooks instead of copying margin, font-size,
metadata spacing or right-aligned action geometry inline. A small explanatory
icon next to a label uses `.sx-hint-icon`; its muted color and spacing belong
to `BackendUiAsset`, not to a controller view. The reusable
`.sx-quick-access-favorite-btn` geometry, hover and keyboard-focus states also
belong to `BackendUiAsset`; a shell theme may render the quick-access panel but
must not duplicate this button primitive or its palette.

For document-like headers with content on the left and status/actions on the
right, use `.sx-model-header--split`, `.sx-model-header__main`,
`.sx-model-header__side` and `.sx-model-header__status-stack`. Secondary due
date or completion copy uses `.sx-model-header__status-note` and its semantic
modifier; the primary state remains a shared `.sx-status` variant. Compact
button groups use `.sx-model-header__toolbar`, and disabled/inactive model
state inside the title uses `.sx-model-header__state` with a semantic status.
Do not create bill-, document-, contractor- or user-specific copies of this
responsive geometry.

Use semantic inputs instead of project selectors that override vendor geometry:

- `--sx-color-accent`, `--sx-color-accent-hover`,
  `--sx-color-accent-contrast`, `--sx-color-accent-soft`;
- `--sx-color-canvas`, `--sx-color-surface`,
  `--sx-color-surface-raised`, `--sx-color-surface-muted`,
  `--sx-color-surface-hover`;
- `--sx-color-text`, `--sx-color-text-muted`,
  `--sx-color-text-subtle`, `--sx-color-border`;
- `--sx-interactive-surface-*` for default, hover, active, focus, selected and
  disabled states shared by ordinary actionable rows/cards and collection
  items;
- `--sx-radius-control`, `--sx-radius-panel`, `--sx-shadow-panel`;
- `--sx-button-primary-*`, `--sx-button-secondary-*` and
  `--sx-button-danger-*`, `--sx-button-disabled-*`, button height/radius/gap,
  transition, focus and loading-indicator variables;
- `--sx-form-background`, `--sx-form-section-*`,
  `--sx-form-control-*`, `--sx-form-label-color`,
  `--sx-form-help-color`, `--sx-form-error-*`,
  `--sx-form-required-color`, `--sx-form-field-*`,
  `--sx-form-hint-*` and
  `--sx-form-actions-*`;
- `--sx-scrollbar-*` for native scrollbars and the compatibility adapter over
  third-party jQuery Scrollbar variants;
- `--sx-filter-wrapper-*`, `--sx-filter-panel-*`,
  `--sx-filter-label-color`, `--sx-filter-control-*`,
  `--sx-filter-search-icon-color` and `--sx-filter-chip-*`;
- `--sx-overlay-*`, `--sx-menu-*` and `--sx-modal-*`;
- `--sx-popover-*` and `--sx-calendar-*`;
- `--sx-alert-default-*`, `--sx-alert-info-*`, `--sx-alert-success-*`,
  `--sx-alert-warning-*` and `--sx-alert-danger-*`;
- `--sx-file-*` for reusable upload controls and their preview, drop zone,
  progress and error states;
- `--sx-backend-theme-accent`;
- `--sx-backend-theme-accent-contrast`;
- `--sx-backend-theme-accent-soft`;
- `--sx-backend-theme-border-color`;
- `--sx-backend-theme-row-border-color`;
- `--sx-backend-theme-header-color`;
- `--sx-backend-theme-text`;
- `--sx-backend-theme-muted`;
- `--sx-backend-theme-surface`;
- `--sx-backend-theme-hover`;
- `--sx-backend-theme-radius`;
- corresponding `--sx-collection-theme-*` action and collection variables.

Define values at the theme root. Keep component CSS based on derived
`--sx-backend-grid-*` and `--sx-collection-*` variables. This allows light and
dark themes to change values without rewriting components.

Use `.sx-interactive-surface` on an ordinary actionable link, compact card or
navigation row. It belongs to `BackendUiAsset`, so it is available without
registering Grid/List JavaScript. `sx-collection-item--interactive` maps its
collection-specific background and geometry onto the same token family.
Projects may set `--sx-interactive-surface-color` and related brand values on
a component, but must not duplicate its hover/focus/active selectors. Broad
project anchor rules must exclude `.sx-interactive-surface`.
Project-wide root mappings that must override both vendor palettes should use
`:root, html[data-sx-theme]` or an equivalently specific theme-root selector;
a lone `:root` can lose to the vendor dark-theme selector despite later asset
registration.

Use `.sx-button` as the renderer-independent button primitive and add exactly
one semantic variant: `.sx-button--primary`, `--secondary`, `--danger`,
`--success`, `--warning` or `--info`. Use the latter three for meaningful
workflow state transitions, not merely to decorate unrelated actions. Wrap
adjacent actions in `.sx-button-group` instead of adding margins to each
button.

Use `.sx-chip` for compact interactive toggles and filters, with
`.sx-chip--compact` for dense toolbars. State is expressed through
`aria-pressed="true"` and the compatibility `.is-active` class; loading uses
`aria-busy="true"` or `.is-loading`. Use `.sx-icon-action` for a square or
round icon-only action and always provide an accessible name. Both primitives
must keep visible `:focus-visible` treatment and consume the shared
`--sx-chip-*` / `--sx-icon-action-*` variables.
Standard Bootstrap/Unify `.btn` controls remain supported by the compatibility
adapter and consume the same token family. Collection actions deliberately
emit both contracts, for example
`.sx-button.sx-button--primary.sx-collection-action.sx-collection-action--primary`,
so existing collection geometry hooks keep working while state behavior stays
universal. Disabled controls must support native `disabled`,
`aria-disabled="true"` and historical disabled classes. Loading is opt-in
through `.sx-button--loading` or `aria-busy="true"`; do not invent a separate
project spinner.

Button default, hover, active, keyboard-focus, disabled and loading rules
belong to `cms-backend`. `cms-theme-unify-v2` may reassert those semantic
states after its historical Bootstrap stylesheet because it loads later, but
it must not define an independent component palette. Project CSS may override
brand variables such as the primary gradient, contrast, shadow and active
filter. It must not contain late `.btn-primary:hover/:focus/:active` rules
with fixed colors: those rules silently break both theme contrast and the
shared state contract.

The user-facing switch has exactly two choices: light and dark. With no stored
choice, the layout may initialize either value from
`prefers-color-scheme` before CSS loads. After an explicit choice, persist that
light/dark value and do not let an operating-system change override it. Apply
the initial `data-sx-theme` in an inline head bootstrap to prevent a flash of
the wrong palette.

When adapting an old component, first replace fixed colors with semantic
tokens. If a base asset loads fixed colors after `BackendAsset`, correct the
asset dependency order rather than escalating selector specificity.
Third-party field themes such as Krajee Select2 may be registered dynamically
after `BackendFormAsset`. Keep their narrowly scoped compatibility rules in
the backend form asset, qualify inline selections by `form.sx-backend-form`,
and qualify detached dropdowns by `html[data-sx-theme]`. Do not move those
rules into a site project or duplicate them in every layout theme.

Bootstrap alerts, dropdowns, modals, popovers and date/time picker colors
belong to `BackendUiAsset`. Do not keep fixed `.alert-*` colors in an
application layout theme. Grid and `ListViewWidget` pagination geometry belongs
to `BackendAsset` and must use the same collection palette. Their toolbar,
body and footer geometry also belongs there and is configured through the
shared `--sx-collection-*` tokens. The reusable
`skeeks/yii2-ajax-file-upload` package owns its upload geometry and consumes
the shared `--sx-file-*` contract with safe fallbacks, so it remains usable
without `cms-backend`. A concrete application theme may adapt its own window
implementation: for example,
`cms-theme-unify-v2` keeps Fancybox drawer geometry in `admin.css` and maps its
overlay, iframe surface, shadow and close button to the shared
`--sx-overlay-*` and `--sx-modal-*` tokens in `unify-theme.css`. The iframe
must be flush with the drawer edge; its close action overlays a safe content
gutter instead of occupying a separate full-height rail. The iframe document
must initialize the same stored light/dark choice independently, so verify both
the parent shell and the frame content.

Right-click row actions are a shared backend interaction owned by
`ControllerActionsColumn` and `AjaxControllerActionsWidget`. Resolve the trigger
from the row's direct `.sx-controller-actions-td`; never use the first nested
action trigger from an arbitrary cell because related entities may expose their
own action menus. A pointer-position anchor is only an invisible implementation
detail: remove presentation and minimum-size classes, remove its contents, keep
it non-interactive and delete it after the popover closes. Context menus and
action popovers use the shared `--sx-menu-*` palette in both themes and do not
show a Bootstrap arrow/notch. No technical caret proxy may remain visible in a
grid. Preserve explicit nested action clicks, ordinary links, PJAX and legacy
controller behavior.

Historical `grid.css` applies a light `text-shadow` to table headers.
`BackendAsset` must explicitly neutralize it on both the header cell and its
sorting link; otherwise dark-theme headings look blurred even when their color
is correct. Keep pagination adapters valid for both the canonical
`.sx-collection-view` root and direct legacy `.sx-backend-grid` renderers.

An ordinary page that builds a form directly with Bootstrap `ActiveForm`
instead of `BackendModelAction` must register `BackendFormAsset` and add the
`sx-backend-form` class. A class without the asset is insufficient: late
Krajee Select2 selections retain fixed white/gray surfaces. Page-specific
cards, report summaries and chart chrome may keep their own geometry, but
their colors must consume `--sx-color-*`, surface, border and panel tokens.

## Model cards and entity links

Use `BackendModelHeader` as the canonical renderer for new and migrated model
headers. It owns the semantic hierarchy, optional image, conventional
ID/date/author metadata, responsive side composition, safe back link and the
standard destructive action. Domain `_model_header.php` files provide plain
title text and deliberately trusted `titleSuffix`, media, `metaItems`, status,
toolbar, actions or side slots; they must not copy the outer header or
Bootstrap grid.
When one domain repeats the same metadata policy, create a thin domain adapter
instead of duplicating the renderer or forcing unrelated models through it.

Use `BackendQuickAccessFavoriteButton` for quick-access favorites. Shared
backend code owns markup, active state and interaction; domain code supplies
only the serializable entity payload. Keep destructive actions in the model
header action slot and retain their confirmation runtime. A destructive action
must never become the default entity link.

Render a related or primary entity with `BackendEntityLink`. It keeps a normal
backend action URL for keyboard and no-JavaScript fallback while progressively
enhancing the same link into the shared drawer. With no explicit `action`, load
the target controller's available model actions, preserve their sorted
`priority` order and open the first action. The href without an `action` is
the controller's `model-actions`: a plain request (a new tab, no script)
redirects to the same first action, skipping one with a confirmation or a
POST, so a user who may only view never lands on a forbidden `update`. Pass
`action` only for an intentional override. A controller-owned `view` may therefore lead for that
entity without adding `view` globally to `BackendModelStandartController`.
Pass encoded text via `label`; use `content` only for deliberately trusted
composed markup.

Use `BackendEntityLinkColumn` for a grid primary entity. Configure
`controllerId` explicitly and use `viewAttribute`, `modelIdAttribute`, `url`,
`urlParams`, `linkOptions`, `content` and `tag` only for real domain
differences. `DefaultActionColumn` remains a compatibility facade: it derives
the owning controller route from the grid view context and that controller's
model primary-key attribute, then delegates all rendering to
`BackendEntityLinkColumn`. New or deliberately migrated grids should prefer
the explicit canonical column, especially for entities owned by another
controller.

`BackendModelStandartController` must not provide a global `view` action. A
controller that needs a safe read-only card registers `BackendModelViewAction`
explicitly and links to it explicitly; its standard `model-view` renderer uses
`BackendSurfaceWidget`.
The standard `model-log` renderer and CMS activity-list items also use the
canonical surface contract and must not register `BackendBlockAsset`.
Existing custom cards may retain the functional `BackendPanelAsset`
registration during migration. Old block views register `BackendBlockAsset`
explicitly or rely on the temporary Admin shell dependency; the UPA shell does
not provide that compatibility dependency. New cards use
`BackendSurfaceWidget`. Never use `delete` or another destructive
action as the fallback card.

Use `.sx-detail-layout`, `__aside` and `__main` for responsive master/detail
pages. Legacy cards may retain `.sx-block`, `.sx-block-title`,
`.sx-block-content`, `.sx-label`, `.sx-value-row`, `.sx-value` and
`.sx-edit-btn`; `BackendBlockAsset` owns their compatibility presentation. New
simple blocks use `BackendSurfaceWidget` instead of adding page-local geometry.

When a workflow has terminal statuses, make its card read-only through one
shared domain access predicate used by visible edit/process actions, inline
contact controls and their server endpoints. Returning a terminal record to
active work is a separate explicit POST action in the model header, guarded by
the corresponding reopen predicate and the model's allowed-status transition;
clear terminal timestamps and fields through the normal model lifecycle rather
than bypassing validation with a direct database update.

The shared Ajax action runtime must subscribe to one-shot completion handlers
before starting the content request so cached or immediately completed
responses still open on the first click. Do not accumulate completion handlers
or hidden action proxies in the DOM.

Stateful domain widgets may define semantic variables in `cms-backend` while
keeping their product markup in `skeeks/cms`. For the worker task calendar,
working days use the accent header, non-working days use the muted surface and
expired tasks use danger tokens. Variant selectors must be at least as
specific as the base `table.sx-calendar-day` selector, and all header
text-shadows must be neutralized. Tree widgets likewise keep hierarchy and
drag controls in their own asset, but text, hover, inactive, search and action
colors must use theme tokens rather than black, white or silver literals.

Bare backend `pre` diagnostics also belong to `BackendUiAsset` and use the
`--sx-code-*` contract. Detail-view code surfaces derive from the same
background token. Do not restore fixed `#333`, white or `#f5f5f5` code colors
in a layout or project stylesheet.

Fixed form-action JavaScript owns only sticky/fixed positioning. Its background,
border and shadow belong to `BackendFormAsset` through
`--sx-form-actions-*`; never write a literal light surface from JavaScript.

Both the legacy `BackendFiltersWidgetAsset` and the current
`BackendSearchAndFiltersWidgetAsset` depend on `BackendFormAsset`. Their shared
`backend-filter-theme.css` maps native and Select2 controls to
`--sx-form-control-*`; widget-specific files keep geometry and consume
`--sx-filter-*` for panels, labels, controls, search icons and applied-filter
chips. Legacy `AdminFiltersForm` uses the same token family with light
fallbacks for installations that load it without the modern backend asset.
Filter view actions must use shared button variants; do not set `silver`,
white or other palette values inline. Do not add light-only field colors to an
application theme.

Global action handlers must accept clicks originating from HTML and SVG
elements. Use jQuery predicates such as `closest()` and `hasClass()` instead
of assuming that DOM `className` is a string; SVG exposes a different
`className` shape.

## Verification matrix

At minimum verify:

| Scenario | Expected result |
| --- | --- |
| Zero records, regular user | Page header and rich empty state; no redundant filters |
| One to five records, regular user | Collection visible; filters hidden unless active |
| More than five records | Search and filters visible |
| Active query with zero matches | No-results state, not empty-collection copy |
| Showing manager | Filters and representation controls remain available |
| Simple `index`/`create` controller in `auto` | Page heading and right-side create action |
| Multi-action controller in `auto` | Tabs/actions preserved; no forced page heading |
| `ListViewWidget` | Items, pagination, filters and empty state render without grid-only UI |
| Light and dark variables | Text, surfaces, borders, actions and focus states remain legible |
| No saved theme choice | Initial light/dark value follows `prefers-color-scheme` without a flash |
| Saved theme choice | The same explicit theme survives reloads and is shared by admin and cabinet on the origin |
| Direct `GridViewWidget` | Base grid CSS loads before `BackendAsset`; table surfaces use semantic colors |
| Direct `EmptyStateWidget` | A page without Grid/List receives `BackendUiAsset`, rich empty markup and the semantic CTA in both themes |
| Related collection, zero records | The toolbar/header create action and empty-state CTA carry the same parent parameters and open through the same backend action contract |
| Legacy `.sx-block` | Shared CMS views receive the semantic panel without project CSS; new UPA/admin views use canonical surface/panel classes |
| Model-card data matrix | `sx-data-table` headers, values, borders, links and empty cells plus adjacent `sx-detail-section` blocks follow the active palette without fixed light surfaces |
| Custom model header | Title, metadata, split main/side layout, status stack, toolbar, inactive state, hint icons and actions reuse `sx-model-header__*`/`.sx-status`; no view-local CSS or inline `silver`/fixed palette remains in either theme |
| Disabled bulk actions | Labels, icons, borders and surfaces remain visibly disabled but readable in light and dark |
| Parameterized bulk edit | Selected PKs become a short-lived user-bound token; the standard iframe form validates and updates transactionally; general and related collections reload through `model-update`; no multi-action assets load on a controller without multi-actions |
| Grid/List pagination | Normal, hover, active and disabled pages use the collection palette in both renderers |
| Bootstrap alerts | Default, info, success, warning and danger states remain legible without theme-specific fixed colors |
| Backend form, light and dark | Native controls, labels, help/error states and disabled controls remain legible |
| Legacy and backend validation | Real invalid submissions show semantic summary, required marker, invalid control/focus ring, help text and field hover in both themes |
| Selection controls | Native and Bootstrap checkbox/radio/switch variants plus Grid toolbar/header/row checkboxes share checked, focus and disabled states in both themes |
| Interactive surfaces | Ordinary actionable rows/cards and interactive List items share default, hover, active, focus, selected and disabled tokens |
| Select2, closed and open | Selection, search, options, selected/highlighted states and detached dropdown use the active palette |
| Bootstrap dropdown/modal | Menu items, modal sections, borders, close action and overlay use semantic surfaces |
| Row action popover | The direct row entity opens the correct menu at the pointer; links, border and shadow use the active palette; no Bootstrap notch or leaked caret anchor remains in either theme |
| Date/time picker | Popup, navigation, muted days, hover/today/active states remain legible in both themes and inside a window iframe |
| Ajax file uploader | Toolbar/dropdown and, without transmitting a real file, source-level preview/drop-zone/progress/error rules use `--sx-file-*` in both themes |
| Unify quick access | Edge, opened panel, rows, empty state, close action, status dots and backdrop follow the active palette |
| Unify BackendAction window | Fancybox overlay/drawer and its iframe content use the same active theme in admin and cabinet |
| Fixed form actions | The bar surface, border and shadow follow the active theme without inline white styles |
| Unify drawer edge | The iframe reaches the drawer edge and the close action does not create a separate vertical rail |
| Search and filters | Search, expanded panel, native/Select2 controls, manager actions and applied-filter chips follow the active palette |
| Action click on SVG/icon | No `className.indexOf` error; popover cleanup still runs |

Run `php -l` on changed PHP files and a runtime smoke test for a new renderer.
Use browser testing with multiple authorized users when the page behavior
depends on record count or permissions.

## Delegating related action access

When domain operations must follow a model's settings access, evaluate the
controller's access and its update action's isAllow with the same current
model. Reuse this predicate for tabs and hidden read/write endpoints; keep
operation eligibility and POST guards separately. Do not replace action access
with a role-name check: that loses action permissions and model-aware callbacks.
The delegated action must not call back into the same predicate. Avoid resolving
the filtered modelActions collection from access callbacks because collecting
visible model actions can recursively evaluate those callbacks.
