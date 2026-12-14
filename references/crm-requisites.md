# CRM requisites and lead-owned records

Verified in `skeeks/cms` (lead card addresses, links and requisites, 2026-10-19).

## Requisites (contractors) of an owner record

Requisites are shared `CmsContractor` records linked to an owner through a map
table: `cms_company2contractor`, `cms_lead2contractor`, `cms_contractor_map`
(users). The INN is unique across the whole base.

Add requisites to an owner only through a subclass of
`AdminCmsContractorAttachController` (`create?<owner_param>=<id>`), as
`AdminCmsCompanyContractorController`, `AdminCmsLeadContractorController` and
`AdminCmsUserContractorController` (clients, `cms_contractor_map`) do. It opens the full contractor form and:

- the "Заполнить по ИНН" button (`dadata-inn`) fills fields from our base first,
  then from DaData when the `dadataClient` component exists; without it the
  user gets a "fill manually" message, never a PHP error;
- on save, an existing contractor with the entered INN is only linked to the
  owner (no second record, no "INN already used" error); otherwise a new
  contractor is created and linked in one transaction;
- the "our company" flag is hidden: it belongs to the studio's own entities.

Do not add new INN-only modals that depend on DaData. A subclass supplies the
owner lookup with the manager scope, the access rule, the link save and the
return URL. Removing requisites from an owner deletes only the map row.

`CmsContractorQuery::forManager()` must expose contractors reachable through
every owner a manager can see; lead requisites are visible through
`CmsLeadQuery::forManager()`.

## «Актуализировать данные» — the empty fields from DaData

Verified in `skeeks/cms` (step Д2-2в, 2026-12-14; `tests/contractor-signer.php`,
section 7).

The action `refresh-dadata` of a contractor fills its **empty** fields from
DaData by the INN and never replaces a filled one (the name, the address and
the signer a person typed stay his). It is one code for the requisites of
clients (`AdminCmsContractorController`) and for our own ones
(`AdminCmsContractorOurController`):

- `contractor\DadataRefresh` — the rule: `available()`
  (`\Yii::$app->has('dadataClient')`), `denyReason()` / `isOffered()` (DaData
  is connected, an organisation or a sole proprietor, an INN is set),
  `fill()` (the mapping of `CmsContractor::setAttributesFromDadata()` read
  from a blank record, so nothing stored is replaced; the signer by
  `fillSignerFromDadata()`; a field foreign to the type — «Название» of a sole
  proprietor, the name parts of an organisation — is not taken), `run()` (one
  `save()` of the filled fields only: an error of DaData or of the model
  leaves the record as it was, and an old value of another field does not
  block the filling), `message()` (the filled fields by their labels, or
  «Изменений нет: все поля уже заполнены»).
- `controllers\traits\ContractorDadataRefreshAction` — the action for
  `actions()` (`refreshDadataAction()`: POST only, with a confirmation,
  `accessCallback` — the controller's `canRefreshContractor()` over the right
  of the section), the callback, `isRefreshDadataOffered()` for the button of
  the card header (`views/admin-cms-contractor/_model_header.php`) and
  `refreshDadataFormBlock()` — the same button at the top of the form of the
  requisites when the form is opened without the header (`_sxb[noma]`, the
  window «Исправить» of a contract). The answer carries `data.filled`
  (attribute => value): the open form puts the values into its inputs and
  tells its opener `model-update`, so a list that depends on the requisites
  is asked again. On a page with the header the form does not repeat the
  button.
- A controller of contractors that needs the action uses the trait and
  answers only «who may edit this contractor»; it does not copy the request
  to DaData.
- Without DaData the button is absent and a direct request is answered in
  words (`DadataRefresh::NO_SERVICE`), never with a PHP error. Tests replace
  the component (`ContractStandDadata` of `tests/support/contract-stand.php`):
  no request leaves the stand.
- For a contract the action is an ordinary edit of the requisites: a fixed
  contract keeps its snapshot, the file of a draft becomes «данные
  изменились». It adds no code to the contracts.

## Contact blocks of CRM cards

Phones, emails, addresses, requisites and links in the company and lead cards
are rendered only by `skeeks\cms\widgets\admin\CrmContactBlockWidget` (styles:
`CrmContactsAsset`, `crm-contacts.css`). It wraps `BackendSurfaceWidget` and
gives every block the same grammar: a quiet "?" hint in the header
(`hintIcon()`), rows with a type icon, muted label, value, optional note and
actions (`menu()` for the controller "⋮" menu, `iconButton()` for call/SMS/
write), a muted empty state and a dashed full-width "+ Добавить …" button
(`addButton()`). Cards pass data and permissions (`addRoute => null`, empty
actions) and may add density options through `surface`; they do not write
their own row markup. A new CRM card (client, deal) reuses the widget.

Phone and email row actions go through
`CrmContactBlockWidget::contactActions($type, $value, $owner, $defaults)`.
The card passes its defaults keyed by id (`sms`, `call`, `mailto`) and the
class-level `EVENT_CONTACT_ACTIONS` lets another package replace, add or
remove them (for example a "write a letter" dialog instead of `mailto`).
Handlers check their own permissions; a lead the employee cannot work with
passes no phone defaults. Do not edit card views to add channel buttons.

Icons are semantic `BackendIcon` names (`phone`, `mail`, `message`,
`map-pin`, `id-card`, `link`, `more-vertical`, `help`, `close`, `plus`), never
icon-font classes. `CrmContactBlockWidget::icon()` falls back to the matching
icon-font glyph when the installed `cms-backend` lacks a name, so `cms` can be
released before the icon set. The row "⋮" menu is shown on hover/focus only on
pointer devices (`@media (hover: hover)`); touch screens keep it visible.

## Records that belong to a lead

Phones, emails, addresses and links of a lead use
`controllers\traits\LeadContactActions`: create/update/delete only for who
works on the lead (`canBeWorkedBy`, `CrmAccess::isLeadWorker()`), the lead id
of a new record comes from `<FormName>[cms_lead_id]` in the request and of an
existing one from its saved value, and the flat cross-lead `index` list is for
administrators only. New lead-owned record types reuse the trait instead of
copying the checks.

Phones, emails, addresses, links and requisites of a lead are «данные
обращения» (П2г, 2026-10-30): the phone, email, address and link controllers
pass `leadContactActions(…, true)`, so `create` and `update` are refused to
everybody (hidden and 403 on a direct request), `delete` stays for the lead
worker; `AdminCmsLeadContractorController` refuses `create`, `detach` stays.
Only incoming sources write them; a manager adds them to the company or the
person — see "A deal by an employee always has a client" in
`crm-duplicates-and-triage.md`. When the deal gets a company (sorting,
«Клиент сделки»), `LeadTriage::copyRequestDataToCompany()` copies addresses,
links and requisite links into it (a new company, or "edit" level and above),
skipping values it already has.

Lead addresses and links mirror the company tables field for field, so
`AdminCmsLeadCompanyController::linkCompany()` copies them (and links the
lead's contractors) into the company created from the lead, skipping values the
company already has.
