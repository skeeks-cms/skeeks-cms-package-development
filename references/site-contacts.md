# Contacts of a site: phones, emails, addresses, social links

Verified 2026-12-28 on a disposable stand on what became `skeeks/cms` 6.4.9.114, `skeeks/cms-mcp` 1.0.37 and
`skeeks/cms-site-blocks` after 1.3.0 (step Ш2-6 of `platform-plan/sites`).

- `cms_site_phone`, `cms_site_email`, `cms_site_address`, `cms_site_social` have `is_active`. A record is hidden instead of being deleted; the API has no deletion.
- **Output for visitors** goes through the relations of `CmsSite` (`cmsSitePhones`, `cmsSitePhone` and the like): they give only the shown records. A theme or a project does not
  filter anything itself, but must live with none: `$site->cmsSitePhone` may be null.
- **Whoever needs all of them** (administration, API, clean-up, synchronization) queries the model: `CmsSitePhone::find()->andWhere(['cms_site_id' => $id])`.
- **A direct query for visitors** adds the condition by `CmsSitePhone::onlyVisible($query)`: before the migration there is no column and the method changes nothing.
- Contacts of one address (`cms_site_address_phone`, `cms_site_address_email`) have no switch: they go together with the address.
- `latitude` and `longitude` of an address are both set or both NULL, a half is a validation error. Draw a map only when at least one shown address has a point.
- Saving a contact drops the cache of blocks and of the assembled header by the tag of the table; a query past the model does not.

## Working hours through the API

`work_time` of the site, an address and a store has one form, the one the administration keeps and the theme and blocks read:
`[{"day":[1,2,3,4,5],"startHour":9,"startMinutes":0,"endHour":19,"endMinutes":0}]`. `skeeks/cms-mcp` checks it in one place (`services\WorkTime`) for every record
and refuses the rest with an example; the same list as a JSON string is accepted. A free-form field saved "successfully" and shown nowhere is worse than a refusal.
