# Contacts of a site: phones, emails, addresses, social links

Verified 2026-12-28 on a disposable stand against the unreleased `skeeks/cms` after 6.4.9.113, `skeeks/cms-mcp` after 1.0.36 and
`skeeks/cms-site-blocks` after 1.3.0 (step Ш2-6 of `platform-plan/sites`).

- `cms_site_phone`, `cms_site_email`, `cms_site_address`, `cms_site_social` have `is_active`. A record is hidden instead of being deleted; the API has no deletion.
- **Output for visitors** goes through the relations of `CmsSite` (`cmsSitePhones`, `cmsSitePhone` and the like): they give only the shown records. A theme or a project does not
  filter anything itself, but must live with none: `$site->cmsSitePhone` may be null.
- **Whoever needs all of them** (administration, API, clean-up, synchronization) queries the model: `CmsSitePhone::find()->andWhere(['cms_site_id' => $id])`.
- **A direct query for visitors** adds the condition by `CmsSitePhone::onlyVisible($query)`: before the migration there is no column and the method changes nothing.
- Contacts of one address (`cms_site_address_phone`, `cms_site_address_email`) have no switch: they go together with the address.
- `latitude` and `longitude` of an address are both set or both NULL, a half is a validation error. Draw a map only when at least one shown address has a point.
- Saving a contact drops the cache of blocks and of the assembled header by the tag of the table; a query past the model does not.
