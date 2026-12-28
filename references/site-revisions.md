# History of site texts: pieces, revisions, a return

Verified 2026-12-27 against `skeeks/cms` 6.4.9.108 (6.4.9.107 could lose a former text; `revision\Revisions`, `HasRevisionsTrait`, `TextPatch`, `models\CmsSiteRevision`;
`tests/text-patch.php`, `site-revisions-stand.php`, `site-revisions-race.php`, `site-revision-migration-db.php`) and
`skeeks/cms-mcp` 1.0.34 (`CmsRevisionService`, `RevisionToolProvider`; `tests/html-patch.php`, `content-create.php`), PHP 8.1 and 8.2.
Limits and tests are in the packages' `AGENTS.md`.

## What is kept

- Texts: `description_short`, `description_full` of a section and a record; `header_custom_html`, `footer_custom_html`, `css_code` of a
  theme. Any save through the model is kept, whoever makes it. `updateAll()`, `updateAttributes()` and SQL go past the events: no
  history and no drop of the table cache, so the site may go on showing the former text. The value they put is found and kept
  (`outside`) when the text is changed next.
- The latest revision is the present value. The history of a text begins with its first change: the value before it is kept as
  `initial`, without an invented author.
- The value being replaced is read from the database right before the save, not taken from the loaded record: a form opened
  long ago would otherwise lose what was written meanwhile. It stands right before the new revision, even when the history had the
  same text long ago, and the same change never removes it by the limit. `before` of an answer is found by the text itself.
- Saves that change these texts of one record go one after another under a named lock of the database, without a transaction
  around the save: what packages do after a save works as before. A save that waits over 3 seconds goes on without the lock.
  The lock is taken on the master (`useMaster()`): with replicas Yii sends `SELECT GET_LOCK()` to one of them, where nobody waits for it.
- A revision is written right after the UPDATE and before the handlers of the save. When a handler fails, the former text is in the
  history and the exception of the handler comes out unchanged; when the save was inside a transaction that is rolled back, its
  history goes with it. A handler that saves the record once more does not break the chain.
- An ordinary save never fails because of its history. The one exception is a deadlock inside a transaction: the database has
  undone the whole of it, and the save must say so. `replace()` and `restore()` are the opposite: no history — no change.
- Imports of products from the console are not kept by default (`productsFromConsole`).

## Writing a text from code

- A whole text: set the attribute and `save()`, nothing else is needed. Change them only so or through `Revisions`,
  never with `updateAll()` or `updateAttributes()`.
- A piece: `Yii::$app->siteRevisions->replace($record, $field, [['old' => …, 'new' => …]], $revision)`. It locks the row and looks for the
  piece in the text of that moment, so changes of others beside it stay. A refusal is `RevisionException` with `reason`.
- `state($record)` gives `[field => ['revision' => '12-9f8e…', 'number' => 12]]`. The second half is a fingerprint of the text,
  so a change past the history is noticed as well; a bare number is accepted too.
- A whole text in place of the one that was read: `set($record, $field, $value, $state)`; `null` takes a setting of a theme away.
- Several texts together (from 6.4.9.110): `together($records, $change)`. A named lock taken inside of somebody's transaction is given back before the
  commit, and the next save reads the former text; `together()` holds the locks of all the records until the commit and takes them in one order.
  It relies on several named locks of one connection: MySQL 5.7.5, MariaDB 10.0.2 and newer. Lock your own rows first in `$change`, read after that. Without a lock and after a deadlock it refuses (`busy`), it never goes on as a save does.
- Revisions something still leads to: `siteRevisions.keepers['<code>'] = callable(int[] $ids): int[]`, those of them the limits must leave.
- A package may keep more attributes: `siteRevisions.treeFields` of a section (from 6.4.9.110), `elementFields` of a record (after 6.4.9.113). It is changed as a whole. What must be true before such
  a value is put or returned is a callable of `siteRevisions.guards`: it is asked under the locks and refuses with an exception; ordinary saves are not asked.
- A return: `restore($revision, $state, $confirm)`. With somebody else's later change it changes nothing and gives `later`; it
  goes on only with `$confirm` and the whole `revision` of that very answer: the number and the fingerprint must both be the present
  ones. The text alone is not enough, others may have changed it and put it back since; the bare number is not either. A piece
  (`replace()`) needs only the same text. A person by hand and a program under the same account are
  different authors: compare user, source and client, not the user alone.
- Tell the history where a change comes from with `setContext(['api', 'name'])` and put the former context back in `finally`.

## Assistants and other API clients

Whoever has read a text passes `revision` with `cms_html_patch` and `cms_revision_restore`, always. Without it a piece goes into the
present text, which the caller has not seen; it is left out only when the text was not read at all.

## Traps

- A hook on every save of a model that is also shown in lists belongs in overridden `beforeSave` / `afterSave` (a trait), not in a
  behavior: behaviors are made for each loaded record.
- `cms_theme.config` is `TEXT` (64 KB for all settings together) and older tables are `utf8` without emoji. Without the strict mode
  the database cuts such a value silently, and a cut `config` cannot be unserialized: the theme loses all settings. A writer
  checks the size first and reads the value back inside the transaction.
- In a locking transaction read the row `FOR UPDATE` first: a plain select before it fixes an older snapshot.
- Drop the table cache once more after the commit: the save drops it before, and a page shown meanwhile can cache the former value.
- A column default may be older than the model (`cms_content.is_allow_change_tree` = 'Y' where the rule wants a number):
  `loadDefaultValues()` of `CmsContent` makes it invalid; leave the defaults to its rules.
- A kind of content without a template named by its code answers 500 on the pages of its records: give it `view_file`
  (`default` in Unify) or `is_have_page = 0`.
