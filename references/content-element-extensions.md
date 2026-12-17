# Package extensions of content elements

How a package adds its own data to elements of a content without changing
`skeeks/cms` — the pattern of `shop_product` (verified 2026-12-17 with
`skeeks/cms-ceramic3d`, `tests/sync-stand.php`).

- The extension is a package table with `id` = `cms_content_element.id`
  (no auto increment), a foreign key to the element with `ON DELETE CASCADE`
  and the element's `cms_site_id` copied for site-scoped queries. The page,
  URL, SEO, sitemap, sections, main image and gallery stay the element's.
- Which content holds these elements is a setting of the package component,
  not a fixed code; an installer may create the content and a section and must
  save the setting on the level administration uses (component-settings.md).
- Deleting the element removes the extension row by the foreign key. When the
  package must react (remember an imported record as excluded, delete files
  it owns), listen class-level from a bootstrap class:
  `Event::on(CmsContentElement::class, ActiveRecord::EVENT_BEFORE_DELETE, ...)`
  — it also fires for `ShopCmsContentElement` and other subclasses. Read the
  extension row in BEFORE_DELETE (the cascade has removed it by AFTER_DELETE)
  and delete own files in AFTER_DELETE.
- If the admin action «Удалить» of the package's own list should remove the
  whole record, let the extension model's `delete()` delete the element.
- Images of an imported element: `image_id` and `imageIds` are owned by the
  element, and replacing them deletes the previous storage files
  (`HasStorageFile`, `HasStorageFileMulti`). Never point a package row and the
  element at the same storage file; keep one file per role and revalidate a
  remembered file id before reuse. Files the element does not reference
  (panoramas, attachments) are the package's to delete.
- An imported field that people may edit on the site (the name) is overwritten
  only while it still equals the last value the import wrote (kept in the
  extension row); otherwise the site's edit wins.
