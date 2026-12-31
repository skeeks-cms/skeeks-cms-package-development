# Content properties (характеристики)

Applies to every programmatic writer of `cms_content_property` and
`cms_content_property_enum`: migrations, server scripts, imports and API
services. Administration (`/cms/admin-cms-content-property`) is the reference
behavior.

## Prefer the API on installed sites

`skeeks/cms-mcp` exposes `cms_content_property_create/update` and
`cms_content_property_enum_create/_create_batch/update` (administrator role,
`cms.content.write`). Use them for site data instead of one-off server scripts.
Migrations remain the tool for properties that project code depends on.
The package's `AGENTS.md` owns the tool contract.

## Model contract

- `component` is a `Yii::$app->cms->relatedHandlers` id
  (`PropertyType*` class). Do not write `property_type` or `is_multiple` by
  hand: `RelatedPropertyModel::_processBeforeSave()` copies them from the
  handler on every save.
- Store `component_settings` as the handler's `toArray()` after
  `load($settings, '')` and `validate()` on a cloned handler, as the
  administration create/update actions do. `PropertyType::toArray()` drops
  `property`; do not pass `id`, `code`, `name` or `property` as settings.
- `getHandler()` caches the handler on the model. Set `component` and
  `component_settings` before anything reads `$model->handler`, or reload the
  model; otherwise save derives the type from the stale handler.
- The `Serialize` behavior is attached before the model's own before-save
  handler, so `component_settings` is already a string inside
  `_processBeforeSave`. Since `skeeks/cms` 6.4.9.96 `getHandler()` builds the
  handler from `getComponentSettingsArray()`, which unserializes a string
  (`allowed_classes=false`; empty or broken → `[]`), so a plain
  `findOne()` → change → `save(false)` keeps `is_multiple`/`property_type`.
  Before 6.4.9.96 such a save loaded nothing, used handler defaults and stored a
  `selectMulti` list with `is_multiple=0`; writers that must support older
  cores keep reading `$model->handler` before `save()`. Stand test:
  `tests/related-property-handler-settings-stand.php`.
- Bind contents and sections through the `cmsContents` / `cmsTrees` relations
  (`RelationalBehavior` rewrites `cms_content_property2content` /
  `cms_content_property2tree` after save). `cmsContents` is required; trees
  require `cms_site_id` and should belong to that site.
- `code` is unique per `cms_site_id`. Shop flags live in the same table:
  `is_offer_property`, `is_img_offer_property`, and `is_sticker` (one per site,
  unique index, `0` is normalized to `null`). `is_vendor`, `is_vendor_code` and
  `is_country` are also unique per site and are not edited in administration.
- Administration does not allow changing a list (`L`) property with enum
  values to a non-list component.
- A phone is a text property with `component_settings.fieldElement = 'phone'`
  (`PropertyTypeText::FIELD_PHONE`): input type=tel, soft mask, validation and
  international storage by `PhoneValidator`. Rely on this format, not on the
  property name, wherever code must find phones of arbitrary fields
  ([public-form-protection.md](public-form-protection.md)).

## A kind of property from another package

Register the handler in `components.cms.relatedHandlers`. `cms-shop` adds «Бренд» and «Коллекция» (`properties\ReferencePropertyType`).

- **Give the kind its own letter** (`PropertyType::$code`, one character). Catalog filters, administration, imports and the exchange decide by the letter whose number the value is:
  a brand under `E`, `T` or `L` would be taken for a record, a section or an option. With another letter `value_element_id` and `value_enum_id` stay empty, foreign keys watch them.
- A list keeps its order by the ids of the rows: sort by the key in `initValue()`, return a list.
- Yii binds a closure validator to the model: `$this` inside `addRules()` is not the handler, and a static closure cannot be bound.
- A deleted record that already stands in the property must not stop saving the owner: a form and an import save all properties together.
- `getAsHtml()` escapes a name: the grid of the administration prints it raw.
- The package is removed and the property stays: the core reads it as a text, the first value only.

Optional methods of the handler for the API (`cms-mcp` 1.0.38), without an interface, because the handler is loaded without that package too:
`fromApi($value)` reads a value and throws `UserException` with the reason, `getApiHint(): string` says what to pass; it is answered as `value_hint`.

## Required properties in the API

Records and sections (`cms-mcp`, `RecordProperties`): a new one is refused without them by one answer with codes, names and hints; an update answers only for the passed properties,
so an old record is not locked by another empty one; clearing a required one is refused. The check runs before the owner is saved, and `*_validate` says the same. Products are
written by `saveProperties()` as before: without `properties` a new required one does not stop an exchange, with them all required ones are checked.

## Enum values

- `cms_content_property_enum` rows belong to a list property only.
- The model's default `code` is `md5(rand(1, 10) . time())`: it repeats when
  several values are created within one second. Generate a random code
  explicitly in bulk writers. `code` is at most 32 characters.
- `value` comparisons follow the table collation (`utf8_general_ci`, case
  insensitive); idempotent writers should look up an existing value first.
