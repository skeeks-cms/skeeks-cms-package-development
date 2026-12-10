# CRM contracts («Договоры»)

Verified 2026-12-10 on the skeeks.com Windows stand (`skeeks/cms`, step Д1-1:
tables, section, card tabs, marks; an administrator and an ordinary employee,
light and dark). The plan, the stages and the owner's decisions are in the
platform plan (`platform-plan` `crm/contracts.md`, `crm/contracts-technical.md`,
`crm/contracts-technical-d2.md`); here — only what the code does.

Not built yet, so not described: the link of a service to a contract, the
daily job (auto-prolongation, reminders), the bill and act basis (`cms-shop`),
the API tools (`cms-mcp`), templates and numbering (Д2).

## What a contract is

`skeeks\cms\models\CmsContract` (`cms_contract`) is a contract of a company
(`cms_company_id`) or a person client (`cms_user_id`) — exactly one, as a bill.
It is a different thing from a service (`CmsDeal`): see
[crm-entity-names.md](crm-entity-names.md).

- Kinds: `CmsContractType` (`cms_contract_type`, a site list with the defaults
  of a new contract; the migration gives every site one kind «Договор»).
- Child documents are rows of the same table: `parent_id` + `child_kind`
  (`appendix`, `addendum`, `termination`), one level. A child takes the site,
  the side, both contractors and the kind of its parent in `beforeValidate()`
  and never has its own.
- `replaces_contract_id` — «заменяет договор»; the reverse relation is
  `getReplacedBy()`.
- Files: `CmsContractFile` (`cms_contract_file`) with `role` — a **string**
  (`draft`, `sent`, `signed_our`, `signed_both`, `scan`, `other`); a later stage
  or a package adds its own roles without a migration.
- Sendings: `CmsContractSend` (`cms_contract_send`), one row per sending;
  `sent_at` / `send_method` of the contract are the summary of the latest one
  by its date.
- `CmsContract::ready()` tells whether the tables exist: menu items, card tabs
  and the card action «Договор» are shown only then (the code may be installed
  before the migration).

## Status, state and days

- The stored `status` is `draft`, `active`, `refusal`, `terminated`. A form may
  create a contract as `draft` or `active` (an old signed contract); every
  other change of the status goes through `contract\ContractService`
  (`validateStatus` refuses a changed status of an ordinary save).
- What a person sees is `CmsContract::getState()`: draft, pending (active, the
  start is ahead), active, refusal, expired, terminated. The list filter is
  the same rule in SQL — `CmsContractQuery::state()` / `stateCondition()`.
  Change both together; `tests/contract-states.php` compares them on one set.
- `end_at` and `ends_at_planned` are the **last day**: the term is over when
  the next day begins (`CmsContract::DAY`, `dayEnd()`, `getLastDay()`).
- Day values (`start_at`, `end_at`, the dates of the marks) are midnights of
  the time zone of the date field — the formatter's one. PHP's default zone
  may differ (on the stand a card built with `date()` showed the previous
  day), so make and print them only with `CmsContract::today()`,
  `formatDay()`, `termEnd()`, never with `date()` / `strtotime('today')`.
  `contract_date` is a `DATE` (`Y-m-d`): it is not a moment.

## Actions

`skeeks\cms\contract\ContractService` (through `ContractService::instance()`,
i.e. the DI container) is the only writer of marks. Each method is one
transaction, saves through the model (`save()`, so the model events run) and
writes a feed entry:

| Method | Effect |
|---|---|
| `markSent($contract, $data)` | a `CmsContractSend` row, the summary, a file with role `sent` |
| `signOur()` / `signParty()` | the date, a file (`signed_our`, `signed_both`, or `scan` for a copy signed only by the other side); both signatures turn a draft into `active`, `start_at` defaults to the day of the second one; the second one is refused without a confirmation (below) |
| `refuse($contract, $at, $side, $endsAt)` | `refusal`; `ends_at_planned` defaults to `end_at`, a contract without a term needs the date |
| `terminate($contract, $at, $reason)` | `terminated`; draft children are closed with it, signed ones are not touched |
| `reopen($contract)` | administrator only: back to `draft`, signatures, refusal, termination and the snapshot are cleared, the history of sendings stays |
| `changeParentTerm($addendum, $start, $end)` | only an `addendum`: new dates of the parent and «Срок изменён доп. соглашением №» in its feed; no other term is ever merged |

- Both signatures need a confirmation (owner's decision 10.12.2026):
  `CmsContract::hasSignProof()` — a file with a role of
  `CmsContractFile::SIGN_PROOF_ROLES` (`signed_both`, `scan`) or a sending
  through ЭДО with `edo_external_id`. `needsSignProof()` is true for the second
  of the two marks and for a new contract entered as `active` at once (main and
  child documents alike); the first signature and a draft need nothing. The one
  text is `CmsContract::SIGN_PROOF_ERROR`, said in three places because each
  saves differently: the model rule `validateSignProof` (the form and any
  validated save; it counts `newFiles` / `fileRoles` of the same request, so the
  file and the status come together), `ContractActionForm::validateSignProof`
  (the window: its own file counts) and `ContractService::sign()` after it
  attached the files — the service saves without validation, so the rule must
  be asked there explicitly. An API tool goes through the form and the service
  and cannot bypass it. A scan attached with the other side's first signature
  confirms ours later.
- The confirmation stays: for a contract that is not a draft the form may not
  remove the last confirming file or give it another role
  (`CmsContract::losesSignProof()`, `SIGN_PROOF_KEEP_ERROR`, the same model
  rule). A replacement in the same request, an ЭДО number, or a contract that
  never had a confirmation (entered before the rule) leave the files free;
  «Вернуть в работу» makes a draft and frees them too.
- `denyReason($action, $contract, $user)` / `can()` is the one rule of what is
  allowed: card buttons, `accessCallback` of the actions and the service's own
  guard all ask it. Refusals are `ContractException` (a `UserException`).
- A window of the card is a hidden `BackendModelUpdateAction` whose only form
  model is `contract\ContractActionForm` ([backend-model-controller.md](backend-model-controller.md),
  «Single-record domain operation forms»): `validate()` says everything the
  service would refuse, `apply()` runs it. Its `action` and `contract` are not
  safe attributes — a request cannot switch the action. The API is meant to use
  the same form.
- An action that explains a changed attribute in its own entry passes it as
  «quiet» to the service's `save()`, so the generic «Изменение данных» entry
  does not repeat it (`start_at` at activation, both dates of a changed term).

## Snapshot of requisites

`skeeks\cms\traits\ContractorSnapshotTrait`: columns `<prefix>_type`, `_name`,
`_full_name`, `_inn`, `_kpp`, `_ogrn`, `_registration_date`, `_address`,
`_mailing_postcode` — the set of `cms-shop`
`ShopDocument::fillContractorSnapshot()`. The contract uses the prefixes
`our_contractor` and `contractor`.

- `ensureSnapshot()` fixes both sides once — at the first sending or
  signature; later marks and edits do not rewrite it. Read through
  `getOurRequisites()` / `getPartyRequisites()` («the snapshot, otherwise the
  live contractor», `is_snapshot` tells which).
- With a snapshot, or with child documents, the side and the contractors of a
  main contract cannot be changed (`validateSide`).
- `ShopBill` and `ShopDocument` keep their own code; moving them to the trait
  is a separate task.

## Visibility and writing

- `CmsContractQuery::forManager(User $user = null)` —
  `CrmAccess::clientRecordCondition()` with «своё» = `created_by` or
  `worker_id` among `ownerIds($user)`; `$user` goes all the way down
  ([model-access-queries.md](model-access-queries.md),
  [crm-access-levels.md](crm-access-levels.md)).
- `AdminCmsContractController`: `permissionNames =
  [CmsManager::PERMISSION_ADMIN_ACCESS]` (every employee), the grid and the
  export through `forManager()->cmsSite()`, model actions through
  `ManagerScopedModel` (a hidden contract is 404), no `delete-multi`.
- Writing checks in the model: the client through
  `CrmAccess::validateLeadLink()` (the model has no `cms_lead_id`, so only the
  availability of the client is checked and a hidden client is never named);
  the parent and the replaced contract through `forManager()` of the acting
  employee; `contractor_id` among the requisites of the chosen side;
  `our_contractor_id` — one of ours.
- Deleting: `CmsContract::deleteError()` — only a draft without children (and
  without services once `cms_deal.cms_contract_id` exists), and only its
  author or an administrator (`ContractService::ACTION_DELETE`). The model
  refuses in `EVENT_BEFORE_DELETE` too and removes the storage files of the
  contract after it.
- «Виды договоров» (`AdminCmsContractTypeController`) — administrators; a
  kind with contracts is switched off, not deleted.

## Feed

- Changes of the contract itself: `CmsLogBehavior` + `HasLogTrait`; the marks
  and the snapshot are in `no_log_fields`.
- Marks: `contract\ContractFeed::write()` — one log type per mark
  (`contract_sent`, `contract_signed_our`, `contract_signed_party`,
  `contract_refusal`, `contract_terminated`, `contract_reopened`,
  `contract_term_changed`), registered in `Skeeks::bootstrap()` as labels
  (`logTypes`), a renderer (`log\ContractLogRenderer`) and activity types. An
  entry is written to the feed of the **client** (the company or the person)
  with the contract as the sub-record (`sub_model_code`, `sub_model_id`), so it
  is seen in the client card; `CmsContract::getLogs()` adds the entries whose
  sub-record is the contract, so the contract card shows them too.
- The renderer implements `CmsLogFeedVisibilityInterface`: a limited client
  feed shows only the marks of contracts in `forManager($user)`.
- The «Активность» tab of a company and of a person (`getLogs()`) includes the
  contracts' own entries as an id list (`CmsLogQuery::feedIds()`).

## Interface

- Menu: «Клиенты и сделки» → «Договоры», priority 140 (between «Счета» 130 and
  «Документы» 150); «Виды договоров» in «Справочники».
- The list hides child documents unless the filter «Показывать приложения и
  соглашения» (`with_children`) is on; the rule is the widget-level `on apply`
  of the filters, so it also holds for a saved view without that field. The
  selections of the ready tabs are `CmsContractQuery::control()`
  (`sent_unsigned`, `no_party_sign`, `no_our_copy`, `refusal_soon`).
- Ready tabs are `backend_showing` rows of migration `m261210_110000`: a site
  with named tabs of the section keeps them, an unnamed default tab made by the
  first opening of the section becomes «Все».
- Card tabs: `AdminCmsContractController::cardTab($action, $record)` in the
  `on gridInit` of a `BackendGridModelRelatedAction` of the company and the
  client cards (`CrmCardTabs::PRIORITY_CONTRACTS = 250`); the button «Новый
  договор» is the key `contract` of `CrmCardActionsWidget::recordActions()`
  ([crm-card-blocks.md](crm-card-blocks.md)). Employees who work with a client
  only through their deals get no «Договор» action: a contract has no deal.
- The form: «Компания / Клиент» are two selects with fixed ids, both always
  rendered ([entity-search.md](entity-search.md)); the kind of a new contract
  reloads the form and `applyTypeDefaults()` replaces the term and the
  prolongation; the number is typed by hand with the hint «Последний номер
  этого вида» and a warning (not a refusal) for a repeated one.
- Files of the form (owner's decision 10.12.2026 — one field, not one per
  role): a single `AttachmentsInputWidget` posts tokens as
  `CmsContract[newFiles][]` with the role `newFilesRole` («Проект» by
  default); attached files are listed with a role select each,
  `CmsContract[fileRoles][<storage file id>]` = a role or
  `CmsContract::FILE_DELETE`. The model applies both in its after-save handler
  and touches only files of the contract — not `HasStorageFileMulti`, which
  cannot set a role on the link row ([form-attachments.md](form-attachments.md)).
  «Отправленный» and the signed copies normally come from the action windows.
- The field always posts an empty value too (`<name>=''`): a form model that
  takes its tokens turns the value into a list with a `filter` rule before
  anything reads it (a mark without a file was a 500 otherwise).
- An additional agreement has the optional block «Изменить срок основного
  договора» (`parentStartAt`, `parentEndAt`), applied after the save by
  `changeParentTerm()`.

## Migrations and tests

- `m261210_100000__create_tables__cms_contract` (`RepeatableMigrationTrait`):
  the table comments are part of `CREATE TABLE`; the starting kind is inserted
  only for a site without kinds and only before the last object of that table
  exists; the rollback is refused with contracts, files, sendings, or kinds
  added or changed by people ([package-migrations.md](package-migrations.md)).
- Tests of `skeeks/cms` (stand database, rolled back, shared fixture
  `tests/support/contract-stand.php`): `contract-states.php`,
  `contract-access-stand.php`, `contract-snapshot.php` (the fixture opens a
  cookie-less session before any output, so `$stand->token()` can put a file
  into the temporary upload area; it creates an `active` contract the way the
  service saves, not through the form rule); a separate database:
  `contract-migrations-repeat-stand.php` (every interruption point); contracts
  are part of `crm-leak-audit.php` (sections, cards, every action, card tabs,
  personal contracts of a person).
