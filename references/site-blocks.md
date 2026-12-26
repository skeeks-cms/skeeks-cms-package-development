# Live blocks in the text of a site (`skeeks/cms-site-blocks`)

Verified 2026-12-26 on a disposable stand against the unreleased `skeeks/cms-site-blocks`, `skeeks/cms` after 6.4.9.107 and
`skeeks/cms-theme-unify-v2` after 2.2.2.10 (step Ш2-2а of `platform-plan/sites`). The package's `AGENTS.md` owns its internals.

## Trusted HTML: the only output point

`\Yii::$app->skeeks->trustedHtml($html)` prepares the HTML written by those who may edit the site. A theme or a project template that
prints the text of a section or a record **on its own page**, the own header or footer calls it instead of a plain echo:

```php
<?= \Yii::$app->skeeks->trustedHtml($model->description_full); ?>
```

- Without filters it returns the text byte for byte, so the call is safe on every site with this core.
- A package adds a filter by its code: `components.skeeks.trustedHtmlFilters['<code>'] = [Class::class, 'method']`; the method takes and
  returns a string and must return at once when there is nothing for it in the text.
- Never pass a rendered page, a card of a list, a comment, a review or a search string: blocks run in this HTML.
- `[sx]w=…[/sx]` stays a separate mechanism with a closed list of widgets, because it is searched in finished HTML.
- A project that overrides these templates has no blocks there until it calls the point itself.

## A data source of a package

Register the class name only, the package does not depend on `cms-site-blocks`:

```php
'params' => ['siteBlocks' => ['sources' => ['product' => \skeeks\cms\shop\blocks\ProductSource::class]]],
```

`skeeks\siteblocks\source\SourceInterface`:

| Method | Contract |
|---|---|
| `params()` | `Param` by name; `filter-*` is a family. An unknown or malformed parameter is an error of the block |
| `type($params, $context)` | fields of one element as `template\Type`, with titles; what is not described never reaches a template |
| `load($params, $context)` | `ItemList` of arrays: no models, no objects. The number of queries does not depend on the number of elements |
| `cache($params, $context)` | `CacheRule` with tags and a variant, or `null` when the data depend on the visitor (prices, favorites) |
| `placeScopes($params, $context)` | conditions of places from narrow to wide |

- The source itself limits the site, publication and access. `ids`, `section` and filters only narrow that.
- Load only what the template names: `$context->uses('image')`, `$context->uses('props.city')`.
- HTML goes through `$context->html()`, a picture through `$context->image($file, $alt)`: `thumb` accepts nothing else.
- Equal values of a sort are ordered by id, otherwise paging repeats and loses elements.
- Attribute names of HTML come in lower case: compare codes from them without case.
- Origins (`content_element:90`, or only the kind when the number reveals something) become `data-sx-item`. The attributes
  `data-sx-block`, `data-sx-list`, `data-sx-item` are set by the platform only and removed from everything an author writes.

## Cache of rendered data

- Read the tags before loading and store them with the value (`BlockCache::depend()` before `load()`): with a plain
  `TagDependency` a save between the query and `cache->set()` stays unnoticed until the end of the period.
- `HasTableCache` invalidates before a delete and inside a transaction, while others still read the old rows. `DataTags`
  invalidates after the event and once more on `Connection::EVENT_COMMIT_TRANSACTION`.
- The console and the site have different file caches: what must be seen at once after a console command (the published version of a
  template) is read from the database, the rest waits for the period.
- A menu caches its tree once and the HTML by the set of open items, not by the address of the page.
- Smaller pictures differ between a phone and a computer (`seo.is_webp`, `seo.is_mobile_webp`): both belong to the key.

## Batch addresses

`CmsContentElement::getUrl()` queries `cms_saved_filter` for every record of a content with `saved_filter_tree_type_id`, and
`Tree::getUrl()` loads `redirectTree` lazily and recurses forever when redirects form a circle. A list resolves both in batch and with a
limit (`ContentSource::urls()`, `source\Sections::urls()`). The URL rules remember the models they were asked about, so a partial
`select()` always includes `code`, `dir`, `level`, `cms_site_id`, `redirect`, `redirect_tree_id`.
