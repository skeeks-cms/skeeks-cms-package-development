# Live blocks in the text of a site (`skeeks/cms-site-blocks`)

Verified 2026-12-27 on a disposable stand against the unreleased `skeeks/cms-site-blocks`, `skeeks/cms` after 6.4.9.107 and
`skeeks/cms-theme-unify-v2` after 2.2.2.10 (steps Ш2-2а, Ш2-2б, Ш2-3а, Ш2-3в of `platform-plan/sites`), change sets also `skeeks/cms-mcp` after 1.0.34. The package's `AGENTS.md` owns its internals.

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

### Titles and descriptions

`\Yii::$app->skeeks->metaText($text, $stripTags)` is the same point for `meta_title` and `meta_description`: a block becomes a plain text, not HTML; the caller escapes it as before.
Verified 2026-12-28 on a disposable stand on what became `skeeks/cms` 6.4.9.114 and `skeeks/cms-site-blocks` 1.4.0 (step Ш2-6).

- No block in the text — the same bytes, no package asked. No package, an error, a tag left — the fallback text. A visitor never sees the tag.
- The controllers of sections and records call it already. Code that prints these fields itself must call it: `web\View::beginPage()` replaces blocks by fallback texts only in `$view->title` and
  registered meta tags, and does not run them.
- A package adds `components.skeeks.metaTextFilters['<code>'] = callable(string $text, bool $stripTags): string`. It must leave no trace on the page: no styles, scripts, counters.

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
| `cache($params, $context)` | `CacheRule` with tags and a variant, or `null` when the look cannot be told exactly; what differs between visitors goes into the variant |
| `placeScopes($params, $context)` | conditions of places from narrow to wide |

- The source itself limits the site, publication and access. `ids`, `section` and filters only narrow that.
- Load only what the template names: `$context->uses('image')`, `$context->uses('props.city')`.
- HTML goes through `$context->html()`, a picture through `$context->image($file, $alt)`: `thumb` accepts nothing else.
- What is open now is `$context->page` (`section`, `element`); a `Param::section()` value `current` is already replaced by an id, `current` in
  filters is left to the source. When nothing suitable is open, throw `BlockError('current.missing')`, never drop the filter.
- A linked record of `content` or a section goes through `ContentRecords::linked()` / `SectionRecords::linked()`: the same rule of visibility
  as in a list, one load per field for the whole list, limits before the query (`$context->links`). Declare it with `Type::link()`:
  a template passes at most two links. `cache()` includes the tags of linked records (`ContentRecords::tags()`), and is `null` when a linked
  content checks access per record.
- Data that change by themselves (publication dates) are reported in `ItemList::$until`.
- Site time comes only from `skeeks\siteblocks\SiteTime`: the zone of the formatter, not of the application (project templates run the application in UTC). `date()`,
  `strtotime()` and `Yii::$app->timeZone` print or compare a time shifted by hours. A stored period is the wall time the author wrote and is never converted.
  A date property without a time holds midnight of the application or of the site, by the picker that saved it: `SiteTime::value($value, true)` keeps the day.
- Equal values of a sort are ordered by id, otherwise paging repeats and loses elements. Records of one date are ordered by their priority first.
- Attribute names of HTML come in lower case: compare codes from them without case.
- Origins (`content_element:90`, or only the kind when the number reveals something) become `data-sx-item`. The attributes
  `data-sx-block`, `data-sx-list`, `data-sx-item` are set by the platform only and removed from everything an author writes.

### Data that change past the models

A source whose records are changed by an exchange or direct SQL (products) implements `source\SignedSource`. Next to the ready block lie the ids of its
records and a signature of everything their look depends on; every show compares the signature and nothing else, a difference rebuilds the block at once.

- `signature()` holds the content, not a change date, and exactly what `loadIds()` will read: data taken from memory are signed from the same objects.
- The block is built on one snapshot of the database (`cache\Snapshot`, REPEATABLE READ): `cache()` again, `visible()` or `ids()`, `signature()`, `loadIds()`.
  Comparing the signature before and after a build does not replace it: a value that left and returned meanwhile would leave a wrong card under a right
  signature. `prepare()` runs before the snapshot and creates what the build would create; nothing is written inside, to the database or a shared cache.
- An open transaction of someone else, a preview of drafts or `null` from `cache()` / `signature()` (`return $context->live('the reason')`) — the block is
  shown and not stored. The reason is in the log and in the answer of `cms_view_preview`.
- `visible()` tells which stored records still fit. A record added past the models appears within `SiteBlocks::$listDuration` (5 minutes).

### Working elements in a card

`source\ElementSource` gives tags of a template (`ElementTag`), such as a cart button. The built block keeps an `ElementPlace` there, never HTML; `fill()` draws
all elements of a block at every show, from the storage too. So everything personal is decided in `fill()`, and `ElementTag::FIELDS` lists only what may be stored.
`data-sx-element` is set by the platform and removed from the text of authors. A cover over a card (18+) goes to `ItemList::$covers`.

### Ready HTML instead of records

A package that puts a working element and not records (the form of `skeeks/cms-module-form2`: `blocks\FormSource`, `<sx-block type="form" form="code" button="…">`) implements `skeeks\siteblocks\source\HtmlSourceInterface` and registers in the
same parameter. There are no templates, fields, `min-items` and places.

- `html()` is called for every visitor and never cached, inside the wrapper of a cached list too. Escape every parameter; `[` as well, when the text could become the old `[sx]…[/sx]` insertion, which the core looks for in ready HTML.
- Do not call `run()` of a `WidgetRenderable` there: it writes the ready HTML into the common cache even when caching is off, and turns a failure into text. Render its template.
- Nothing to show is `BlockError`: the visitor sees the fallback text, the reason goes to the journal. `check()` throws the same before publication and returns advice that does not stop it.
- `sample()` names the tags: by `<form></form>` a form inside a form is refused before publication, and replaced by the fallback text if a text was saved past the check.
- It is allowed in a page text, a section, a page of a record, the header, the footer and a wrapper; refused in a card, an empty list and a fragment.
- `offers()` tells the API what can be put on this site. Codes and names only, never recipients.

### A map and choices in a wrapper

`{% part "map", point: "coords" %}` and `{% part "choices", field: "city" %}` stand in the `wrapper` of a block template (`content`, `section`; the map also `contacts`). How a list looks is decided by the template only: a block has no layout parameter.

- They are built from the records of the list, with no second query; `limit` may be up to 200 with them, 60 otherwise.
- The contract with authors: classes `sx-part-map`, `sx-part-choices`, `sx-part-choices__button`, the variable `--sx-map-height`, attributes `data-sx-hidden` and `data-sx-marked`, the event `sx:block:update` on the root of the block
  (`detail.shown` — ids of visible records). A script that depends on the visible cards listens to that event.
- A script of the platform hides an element by its own inline `display: none !important` and gives the former `style` back exactly: a rule in a stylesheet loses to the CSS of the author.
- A map without a visible point takes no space; on its return the service is told the new size (`map.container.fitToViewport()`). The points of `contacts` have no record id (`null`): one card stands for all addresses.
- A script of a template finds its elements by an explicit mark of its own wrapper and is safe to run twice: the same text may stand on a page under two template codes.
- A key of an outside service never goes into the HTML of a block: that HTML is cached and returned by the API. It is put into the page at every render.
- An outside service is loaded when the visitor scrolls to it; without it the list stays and no empty box is left. On quick sites it is off (`params['siteBlocks']['maps']`).
- Ready templates are in `examples/` of the package; a saved copy belongs to the site and is never updated.

### Fields, links and parts of another package

`skeeks/cms-site-blocks` knows nothing about a shop. Besides whole sources a package may add three smaller things; each class is loaded only by the block package,
so it may implement its interface without a Composer requirement.

| Setting in `params['siteBlocks']` | Interface | What appears |
|---|---|---|
| `fields.section.<name>` | `source\FieldSource` | a field of a section: `item.products_count` in `section`, `menu`, the section of a record |
| `links.<class of the property kind>` | `source\LinkSource` | a property that refers to records of the package: `item.props.brands[].name`, `filter-brands` |
| `parts.<name>` | `page\PartSource` | a ready part of the own header and footer: `{% part "cart" %}` |

- **A link field** works like the core ones: the same limits, one load for the whole block, `current` and `same`. `rows()` returns only what a visitor may see: a switched off
  or deleted record is an empty value and is skipped in a list. `current()` names the record whose page is open; without it all such pages share one block.
- **Data changed past the models in a source without a signature**: name a mark of the data by `SourceContext::vary()`; it becomes a part of `CacheRule::$variant`. The rule is
  asked at every show, so the query behind the mark reads only the records the field really holds, never the whole directory. Ask the rule by `SourceContext::ruleOf()`,
  a direct `cache()` loses the marks.
- **Data valid for a time** (a number counted beforehand): `SourceContext::expire($until)`; the ready block does not live longer.
- **A part of the header is drawn at every show.** In the stored header there is only its place, so what differs between visitors never enters the shared cache. A show creates
  nothing: no buyer, no order, no session. A failure of a part leaves the header in place and names the reason in the log.

### Own cards in lists of the theme: place `list`

A template made for a block may draw the cards of lists that the theme builds itself. The list decides which records to show, their order, grid, filter and
loading of the next page; the template gives only its part `item`, with its CSS and fragments.

- The place is `list.<source>`: `product`, `brand`, `collection`, `section`. A section of the catalog may have its own card, `brand` may not.
- A source implements `source\RecordSource`: `loadRecords()` gets the records of the theme and returns **all** of them in the same order, without its own
  selection. A missing record means `null` for the whole list: two kinds of cards are never mixed.
- `source\ListPlaces` tells where the card will not appear (`listWarnings()`) and which pages show it (`listPages()`). It belongs to the package whose theme
  draws the lists. For `section`, a source of the block package, the class is named in `params['siteBlocks']['sectionLists']`.
- A source without a signature reads the records again: those of the theme were read before the cache tags. A card with a number that is valid for a time
  lives no longer than the number (`ItemList::$until`, `SourceContext::expire()`).
- A new list of the theme asks `skeeks\cms\shop\helpers\ListCards::of($source, $models, $cardFile)`; `null` means the standard card.
  `$cardFile` is the standard card file: when a project replaces it, the project file wins.
- **Ask `ListCards::has()` before `beginCache()`.** Ready HTML of the theme knows nothing about templates: an own card inside it would stay after the template
  has changed and would lose its styles. `has()` is not a promise: when `of()` returns `null`, draw the standard cached HTML.

### An own page of a record: place `page`

A template with `purpose: page` draws the page of a record between the header and the footer. Records of a package (brands, collections) get it through
`source\PageSource`, named in `params['siteBlocks']['pageSources'][<source code>]`. The source code is the same as the one of the blocks.

- The controller of the package decides everything about the address first: whether the record is active, redirects, the counter, title and description. Only then it
  asks `SiteBlocks::sourcePage($source, $record)`; `null` means the standard view. Without the block package, without a template and after any failure the
  answer is `null`, so a visitor never sees a broken page.
- A template of one record beats the common one. When it is broken or withdrawn the visitor sees the **standard** page, not the common template.
- `page\OpenedPage` is one page being shown: `head()` changes breadcrumbs, title and robots and is undone when the template fails; `themeParts()` are parts made by
  the theme (`catalog`): they are built before the rest, inserted as they are and do not count in the limits of a template.
- **One owner of the rules of the page.** Breadcrumbs, title, `noindex`, structured data and the catalog live in a helper of the theme that both the standard view and
  an own page call. A second copy drifts, and search engines are told different things.
- Fields that only a page has are data in `item` (`pageItem()`), not ready HTML, and are counted only when the template names them. `$isShown = false` is a preview:
  nothing may be created or saved.
- `openedRecord()` is asked on every page with blocks: no queries in it.

### What `current` means

`PageSource::currentId($source, $record)` tells which record of another source is "current" on this page: the brand of an open collection, for example.

- `null`: there is no such relation at all; the block is refused before publishing.
- `0`: the relation exists, but this record has none, or it is switched off; the list is empty and the block disappears with its heading.
- The value goes on as an `int`. A source must tell it from a code made of digits: a brand may have the code `2024`.

### A second request for a part of the page

Lists of the theme load filters and next pages by a second request to the same address (`PjaxLazyLoad`). On an own page:

- answer it with the catalog alone, before the template and its blocks are built, and recognise it by a container that only an own page has;
- recognise both ways: the header `X-Pjax-Container` and the parameter `_pjax` of the address, because the loading after filters comes without the header;
- count widgets of the catalog from a fixed number: scripts find each other by widget ids, and the second request has none of the widgets that stood above.

### Portions of a list: "Show more"

- A source with portions implements `source\PagedSource`: `ids()` gives all numbers in order, `loadIds()` the records of one portion. `SignedSource` already is one.
  The order must be unambiguous: with equal values the number of the record decides.
- **An open endpoint accepts only what the site has signed.** The key signs the attributes of the tag, the open page and the versions of the template. Nothing about
  the visitor is in it: price, stock and access are decided again at every request. Never take parameters of a block from the browser.
- Numbers sent by the browser may only exclude records that are in the list of this very visitor. A portion is "the first ones not shown yet"; an offset loses and
  repeats records when the list changes.
- The button is drawn at every show and is not kept in the ready block: the key would expire earlier than the cache.
- Two sites on common code must not accept the signatures of each other: what belongs to the site only is a part of the secret.

## A page made of sections

Verified 2026-12-27 on a disposable stand (step Ш2-3б; unreleased). View `site-sections` of a section's page, tables `cms_site_section`,
`cms_site_section_version` (immutable), `cms_site_section_order` (the last row is in force).

- What is on the page now, or would be with drafts, is `section\PageState::of($treeId, $versions, $order)`. A draft reaches it only when passed.
- A section is finished HTML: `html\SectionHtml` allows only what a browser reads exactly as written, so moving it never changes its neighbours. Proved by
  random sections in a real browser, not by the rules alone. The output of blocks is checked again: templates promise nothing about pairs of tags.
- `data-part` (the code) and `data-common` (the visitor's question) stand on the only outer element, or on a `<section>` around. The code is unique on the page
  together with every `data-part` inside of sections; it is judged for the result of the whole change set.
- The right to scripts is judged for the whole page: `PageSnapshot::added($before, $after)`. Code a visitor sees now may move between the text and sections;
  hidden code and code of an untouched section lend nothing.
- `description_full` of such a page stays and is not shown. Whoever reads it for others (a list, a search) asks `PageState::isPage($tree)` first.
- A view of a section's page that works with any theme is brought by `components.skeeks.treeViews`, a tab of the card of a section by `treeActions`, own text in the
  search of the list of sections by `treeSearch`, own data of a copied section by `Tree::EVENT_COPY` (all in `skeeks/cms` AGENTS.md), not by a copy in themes.
- An own screen for a thing that belongs to a section asks the right to that very section: the `update` action of `admin-tree` with the model set, `isAllow` of the
  controller and of the action. The restriction «only own» works then as well. The right to scripts is separate: `cmsSiteBlocks/script`.
- A form that remembers the revision it has read answers a foreign edit with who and when and keeps what was typed; saving over it is a second, explicit step.

## A page of a record

Verified 2026-12-27 on a disposable stand (step Ш2-3в; unreleased). A template with `purpose=page` shows the whole page of a record between the header and the
footer of the site: articles, dealers, works.

- **The point of the core** is `components.skeeks.elementPages['<package>'] = callable(CmsContentElement): ?string`, asked by `ContentElementController::actionView()` after the
  record, the access, the address, the counter and the metadata are done. A package decides none of these again. `null` or any exception is the page of the theme.
- **Places** (`cms_site_view_place`): `page.content.<id>`, with the condition `tree` for a section. The nearest section above the record wins, then the whole
  content, then the theme. The place is chosen before the state of its template: a template taken off in a section gives the page of the theme, not the
  common template; the list of places, the check of a set and a return say so. An assigned template wins over a file of the theme and of the project.
- `services\PlaceStore` is the only writer. What is in force stands in the row of the place, `cms_site_view_place_version` keeps the history and the row points to it. A place
  prepared by a set is switched off and points nowhere, so a reader needs no history. Products have no such pages.
- **Ready parts** `{% part "text" %}`, `{% part "breadcrumbs" %}`, `{% part "schema", type: "article" %}` exist only in the engine of pages. A name and
  arguments are literals. The engine prints a random mark, the platform puts the HTML in afterwards: no template reads it, and blocks run only in the
  template and in `Skeeks::trustedHtml()`.
- **A page is finished HTML**, checked whole after substitution. A text of a record that forgot to close a tag is closed only when nothing is lost (`page\ClosedText` compares
  the result with the source); otherwise this record keeps the page of the theme and the log names it. A fallback leaves no styles, scripts or markup: new
  state of `SiteBlocks` that changes the output belongs to `remembered()`.
- **`filter-<field>="same"`** of `content` takes the value of the same field of the open record. Values are resolved before the cache (`source\PageParams`), so the key holds
  them and not the page. An empty field gives an empty block, never an unfiltered list; fields of a different kind or target are refused, options of a list are compared by
  their text; a linked record closed to the visitor is the same as an empty field.
- **Scripts** are judged by what appears: `PlaceStore::scripts()` before and after, for every place, with fragments and cards of its blocks. Switching a place off may
  bring a script too, when the common template has one.
- **Read nothing before the lock.** A `SELECT` inside of the transaction fixes the snapshot, and a foreign assignment made while waiting stays unseen. Found by real processes; a test
  that only holds a lock did not notice.

## The header and the footer

Verified 2026-12-28 on a disposable stand (step Ш2-3г): `skeeks/cms` 6.4.9.112, `skeeks/cms-theme-unify-v2` 2.2.2.12, `skeeks/cms-site-blocks` 1.2.0. Templates with
`purpose=header` and `purpose=footer`; without a template the theme prints its own, byte for byte as before.

- **The point of the core** is `components.skeeks.siteAreas['<package>'] = callable(string $area): ?string`, asked by the first line of `views/header.php` and `views/footer.php` of the theme,
  before its settings, `custom` included. `null`, a blank answer and an exception are the header of the theme. A project with its own `header.php` keeps it until the file asks
  `Skeeks::siteArea()` the same way; the API says so when a template is assigned (`PlaceStore::projectFile()` reads files of the theme of the site, not of the current one).
- **A site without such a template pays nothing**: whether there is any place is remembered by the cache, no query and no component. A new point asked on every page does the same.
- **Places** are `header` and `footer`, the condition is empty or `tree`. The nearest section above wins, then the site. A search, a login, a cabinet and an error page have no section.
- **Limits of their own** (`areaLimits`), apart from the page and from each other: a long page must not leave the site without a header. A limit hit by a block cancels the whole header, any other
  error of a block is its fallback. A failed header leaves no trace: new state that changes the output belongs to `remembered()` and to the swap of `showArea()`.
- **The assembled header is cached in pieces with places between them** (`page/AreaCache`, `page/AreaTrace`). Search, login, the menu of the phone, forms and every block that is not proved to be safe stay places and run on each request: a block
  of another package's source, with `current`, `same`, `from`, `until`, with `page` or `section` in its template, with a map or choices, without `view`, with an error, or whose source returns `null` from `cache()`. From the cache the template engine
  is not loaded, and the header, the footer and the text of the page cost one query together.
- **A new dependency of the output goes into the key or makes the block a place.** Tags are taken before the block reads its own cache; the header lives no longer than any of its pieces. Every such change is covered by `tests/stand/kept.php`:
  the answer from the cache is compared with the answer of an empty cache over mixed pages, visitors, languages, hosts and sites.
- **Ready parts** `search`, `login`, `mobile-menu` live in the tag `AreaPartTag`; what stands where is decided by the class of the tag, and `sample()` lets the check see the markup. Class names
  `sx-part-…` are a contract with authors and never change. Everything a part takes from data goes through `AreaPart::encode()`.
- **What a place hides counts.** Under a template lies `header_custom_html` of the theme. Switching the place off, a return or a section may bring its script to the visitor, so
  `PlaceStore::scripts()` counts executable pieces of that HTML where no template works, and a set that edits this HTML too is judged by its future text.
- **Data of the site for a template come from the record of its theme** (`theme\SiteTheme`), never from `Yii::$app->view->theme`: in the administration, the API and the console that is another theme or none.
  A default of a theme is not a choice of the client: the logo of SkeekS saved by the form of settings means «no logo».
- A note next to the choice of the header in the settings of a theme: `components.skeeks.siteAreaNotes['<package>']`.

## Change sets

A set keeps drafts of templates, of texts of sections and records and of the header, footer and CSS of a theme; they are published
and returned in one transaction (`changes\ChangeSets`). A new kind of a thing is a class of `changes\ItemKind`, not a new table. A template and the place it is
meant for are checked together, as they will be after the set (`SiteBlocks::withDrafts($views, $places)`).

- A draft remembers the state it was made from. Anything changed on the site since is a refusal of the whole set with who and when.
- The right is the one of the very thing (`cms.tree.write`…), asked when it is added, shown, previewed, published and returned.
- `change_set_id` in a call of the API means «only the draft». `skeeks/cms-mcp` checks it for every tool before it runs: a tool whose
  schema does not name it refuses. Your own tool that honours drafts names `change_set_id` in its schema; otherwise do nothing.
- A tool of `cms-mcp` gets drafts through `params['cmsMcp']['changeSets']` (`tools\ChangeSetsInterface`), without a dependency.
- Whatever a published set can bring back is kept from the limits of the history by `siteRevisions.keepers`.
- What a set does not hold is said before publishing, in `not_in_set`: contacts, logo, hours, forms, stores and settings of a shop, texts of brands and collections,
  `font_css`, files, new sections. A new kind of a thing changes this list too.
- A new section is created with `publish=false` and switched on after the set is published. A returned set is not published again: editions already saved go into a new
  one by `add_view`.

## A page with drafts

A draft may be put into a loaded record only while nobody can save it. The preview makes the database read-only for its request
(`preview\ReadOnlyDatabase`), then substitutes texts on `EVENT_AFTER_FIND` (`preview\Drafts`) and editions in `ViewStore`:

- `SET SESSION TRANSACTION READ ONLY` on every connection right after it opens (`Connection::EVENT_AFTER_OPEN`), and the result is read
  back. The server then refuses `UPDATE`, `CREATE TABLE`, MyISAM and `SELECT … FOR UPDATE` alike, inside of a transaction and without
  one. No row is locked, so saves of the site do not wait for a preview;
- not for a persistent connection: the next visitor would get the ban. An explicit `START TRANSACTION READ WRITE` lifts it;
- a command class that skips writes only keeps the page from falling, it is not the protection;
- a text read as an array and not as a model gets no draft by itself;
- the request has its own cache and session, no login, no cookies, and answers `no-store`; styles of a draft go into the page, not into a
  file; mail of Yii and jobs of `yii2-queue` are stopped, direct calls to other services are not;
- the history of texts is off: its named lock would make a real save wait;
- what other code calls stays an object. `seo->canUrl` is replaced by a silent one, not by `false`: lists with filters name their parameters to it, and the catalogue of a shop answered 500;
- any page of the site can be signed (`cms_change_set_preview` with `url`), the visitor there is always a guest;
- `\Yii::$app->params['siteBlocks']['preview']` holds the reason why nothing is sent from this page; an ordinary page has none. A package whose markup sends something or creates records switches it off by this parameter and shows the reason. All forms of the form constructor do (`ActiveFormConstructForm::turnOff()`), whatever their template is;
- the theme record may be read before `EVENT_BEFORE_REQUEST`: its settings are set again on `beforeRender` of the theme.

## Scripts and the right to them

- One file per page made of published editions: the shared script, then those of fragments and templates that were shown. How it
  reaches the page is the site's choice: `params['siteBlocks']['scriptOutput']`, a class of `js\ScriptOutput`. A site with rules of its
  own names it (`js\PageMark` prints the mark of quick sites). A wrong class means no scripts, never the ordinary way.
- `cms.view.script` is asked when something executable appears that is not there now: when a draft is saved, a set is published or
  returned, an edition is put on the site. `security\Executable::added($before, $after)` compares pieces with what they stand inside of:
  an edit beside a script needs no right, a wrapper that wakes dormant code does. Whatever the parser does not read exactly as a
  browser does counts as executable. The former tools without a change set are not limited.
- The text is judged before blocks are cut out of it, so a joint must never make a tag: `AuthorHtml::seal()` turns `<` at the end of a
  piece into `&lt;`, and anything new that puts the output of a block into a page does the same. Invariant under random test: nothing
  executable in the text means nothing executable in `prepare()` of it. The fallback of a block inside a template holds no code at all.
- A set with a new script is previewed in the browser's sandbox without `allow-same-origin`: the link may be opened by a signed-in
  employee, an empty session on the server does not stop the browser from sending cookies.

- Whitespace of a browser is `[ \t\r\n\f]`; `\s` and `trim()` of PHP know more and must not take part in reading HTML, addresses or CSS.
  A failure of PCRE is a refusal: patterns go through `skeeks\siteblocks\Pcre`, which throws. Parsing is linear and bounded; what is beyond
  a bound is refused or shown as plain text, never silently cut.
- Texts of SQL, pieces of a text the key may not read and the difference between a closed page and an absent one do not leave the API.

## Names of the palette

Templates that must outlive a theme use only `--site-color-primary`, `--site-color-secondary`, `--site-color-text`, `--site-color-bg`,
`--site-color-bg-alt`, `--site-font-heading`, `--site-font-text`, `--site-radius`, `--site-space`, `--site-width`. The names are a contract: a new theme
gives the same ones (`theme\Palette::VARIABLES` maps them to the settings of the present theme). `--sx-color-*` belongs to the administration.
The file of a theme's compiled CSS is common to all visitors, so a theme that writes one offers `inlineTemplateCss()` for a preview.

## Cache of rendered data

- Read the tags before loading and store them with the value (`BlockCache::depend()` before `load()`): with a plain
  `TagDependency` a save between the query and `cache->set()` stays unnoticed until the end of the period.
- `HasTableCache` invalidates before a delete and inside a transaction, while others still read the old rows. `DataTags`
  invalidates after the event and once more on `Connection::EVENT_COMMIT_TRANSACTION`.
- The console and the site have different file caches: what must be seen at once after a console command (the published version of a
  template) is read from the database, the rest waits for the period.
- `updateAttributes()`, `updateAll()` and SQL raise no events: the block changes at the end of the period, or after
  `TagDependency::invalidate(Yii::$app->cache, Yii::$app->skeeks->site->cacheTag)` (the button of the administration does the same).
- A link field without a configured content type may lead anywhere: one content with access per record makes such blocks uncacheable. Set the type.
- A menu caches its tree once and the HTML by the set of open items, not by the address of the page. A template that names neither `active` nor `open` has one copy for all pages.
- `menu` takes its first level from `root` or from `items="catalog|uslugi/seo"`, never both. A switched-off or deleted section leaves the menu with a notice; before publication an unknown one is an error (`CheckedParams`), a switched-off one a warning.
- A short name for menus is an ordinary property of the section type (`cms_tree_type_property_create` in `cms-mcp`), read as `item.props.short_name`. Such a property has no site: it belongs to the whole installation.
- `{{ total }}` is the number of matching records, `{{ count }}` of the shown ones. A wrapper with a number and without `{{ items }}` loads no records: the source counts them (`CountedSource`).
- `contacts`: `phones[].text` is the number for people, `hours` and `hours_full` the working time as one line, on the site and on each address. `value`, `url` and `schedule` keep their meaning.
- Smaller pictures differ between a phone and a computer (`seo.is_webp`, `seo.is_mobile_webp`): both belong to the key.

## CSS of a site written by its editor

`skeeks\siteblocks\css\CssCheck::error()` refuses what leaves the file: `@import`, foreign and relative addresses in `url()`, `image-set()` and the
like (escapes are decoded first), unclosed brackets, quotes and comments, `</`. A stylesheet that belongs to a site is written under the uploads of
the site (`@webroot/uploads/…`) with the hash of its text in the name: `assets` is one folder for all sites of a shared installation, and the
strict headers of quick sites allow styles only from `/assets/` and `/uploads/`. Register it on `View::EVENT_END_BODY` with `depends` on the
bundles registered so far: a file without `depends` is printed before the theme, and `renderAjax()` delivers it the same way.

## FAQPage

One FAQPage per page. `schema="faq"` collects questions of all blocks and prints one JSON-LD before `</body>`; it is skipped when the text of the
page has its own `FAQPage`. A source gives a question and candidate answers per element
(`ItemList::$questions`); the platform keeps the longest one found whole in the visible text of the rendered element, outside the question
itself, and drops the question otherwise (`html\VisibleText`). Own markup is noticed in every trusted area of the page, in any order: the mark is
kept in `View::$params`, because a page area without blocks creates no component. Theme templates that print
`cmsFaqs` of a section have their own microdata: do not ask for both on one page.

## Batch addresses

`CmsContentElement::getUrl()` queries `cms_saved_filter` for every record of a content with `saved_filter_tree_type_id`, and
`Tree::getUrl()` loads `redirectTree` lazily and recurses forever when redirects form a circle. A list resolves both in batch and with a
limit (`ContentSource::urls()`, `source\Sections::urls()`). The URL rules remember the models they were asked about, so a partial
`select()` always includes `code`, `dir`, `level`, `cms_site_id`, `redirect`, `redirect_tree_id`.

## Tests of the package on the stand

- An intentional fault counts only when the named test passes alone on the untouched code; `tests/stand/mutate.php` checks it first. A test that needs the
  previous ones runs after them (`SX_UNTIL`), and the named test itself has to fail. Write new tests independent, the common start is `$GLOBALS['sxBefore']`.
- Directories of the shop are common to the whole database. A test that changes them does it in an unfinished transaction, otherwise the tests running
  beside it see the change.
- The database of the stand is in memory. `tests/stand/clean.php` removes the sites left by tests and compares the records of the stand before and after.
- Compare whole pages with the previous release byte by byte, one kind of device at a time and with an empty cache: fragments kept by the theme remember the format of
  images (`webp` or `jpg`) of the first visitor.
- A faster calculation of prices or access is accepted only after comparing it with the previous one on all combinations of roles, rules and default roles, and with
  answers named in advance: a comparison alone does not see a common mistake.
- Measure speed on mains power only, in pairs, with the order of the two sides alternating; give the quarters, not only the median.
- A fault is noticed only by the named failure. A timeout, a broken file or a lock of a neighbour is «did not take place»: run it again, alone. In a browser keep a control
  run without a fault beside them: when the page does not open at all, every fault looks noticed.
- Ready behaviour and the order of work (`examples`, `docs/shop-by-api.md`) are answers of the API. Tests publish the examples unchanged and check every tool and parameter
  the text names against the real schemas (`ready.published`, `ready.guide`).
