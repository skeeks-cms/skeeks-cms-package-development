# CRM contracts («Договоры»)

Verified 2026-12-10 on the skeeks.com Windows stand (`skeeks/cms`, steps Д1-1:
tables, section, card tabs, marks, Д1-2: the contract of a service, control
lists, the daily job, reminders, Д1-3 in `skeeks/cms-shop`: the basis of a
bill and a document, Д1-5: the fixes of the independent review in the
three packages, and Д1-6: the clarity of the card; an administrator and an ordinary employee, light and dark). The plan, the stages and the owner's decisions are in the
platform plan (`platform-plan` `crm/contracts.md`, `crm/contracts-technical.md`,
`crm/contracts-technical-d2.md`); here — only what the code does.

Templates of contracts, their marks and the file generated from a template
(step Д2-2) are in [crm-contract-templates.md](crm-contract-templates.md).
Numbering and the short form of a creation (step Д2-3) are below, «Numbers».
Not built yet, so not described: PDF and the letter «на подпись» (Д2).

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
  or a package adds its own roles without a migration. A role is written by
  the action that attached the file; a person sees only the kind («Договор»,
  «Подписанный экземпляр», «Другое» — «Interface» below).
- Sendings: `CmsContractSend` (`cms_contract_send`), one row per sending;
  `sent_at` / `send_method` of the contract are the summary of the latest one
  by its date.
- `CmsContract::ready()` tells whether all four tables exist (a migration
  interrupted before the files and the sendings is not ready): menu items,
  card tabs and the card action «Договор» are shown only then (the code may be
  installed before the migration).

## Status, state and days

- The stored `status` is `draft`, `active`, `refusal`, `terminated`. A form may
  create a contract as `draft` or `active` (an old signed contract); every
  other change of the status goes through `contract\ContractService`
  (`validateStatus` refuses a changed status of an ordinary save).
- What a person sees is `CmsContract::getState()`: draft, pending (active, the
  start is ahead), active, refusal, expired, replaced, terminated. The list
  filter is the same rule in SQL — `CmsContractQuery::state()` /
  `stateCondition()`. Change both together; `tests/contract-states.php`
  compares them on one set.
- `end_at`, `ends_at_planned` and `replaced_end_at` are the **last day**: the
  term is over when the next day begins (`CmsContract::DAY`, `dayEnd()`).
  `getOwnLastDay()` is the earlier of the term and the refusal,
  `getReplacedLastDay()` the day a replacement ends the contract,
  `getLastDay()` the earliest of all. A day before another day is
  `CmsContract::dayBefore()`, never `− 86400`.
- A contract in a refusal acts until its last day inclusive (owner's decision
  11.12.2026): its state is `refusal` up to that day and `expired` after it.
  Code that asks «does the contract act now» accepts both `active` and
  `refusal` (see the basis of a bill).
- Day values (`start_at`, `end_at`, the dates of the marks) are midnights of
  the time zone of the date field — the formatter's one. PHP's default zone
  may differ (on the stand a card built with `date()` showed the previous
  day), so make and print them only with `CmsContract::today()`,
  `formatDay()`, `termEnd()`, never with `date()` / `strtotime('today')`.
  `contract_date` is a `DATE` (`Y-m-d`): it is not a moment.

## Actions

`skeeks\cms\contract\ContractService` (through `ContractService::instance()`,
i.e. the DI container) is the only writer of marks, and the model enforces it:

- `CmsContract::serviceAttributes()` — the marks of sending, signatures,
  refusal and termination and the snapshot columns. `safeAttributes()` removes
  them together with `cms_site_id`, `created_by`, `updated_by` and the
  timestamps, so `load()` of a form or an API never fills them whatever a rule
  says (a rule that must validate a mark names it as `!attribute`). A validated
  save that changed one answers with an error (`validateServiceAttributes`), a
  `save(false)` throws `InvalidCallException` in `beforeSave()`.
- `allowTransition()` permits exactly one save: `afterSave()` takes it back,
  and the service calls `endTransition()` in `finally` when the save did not
  happen. A fixture that writes marks directly does what the service does.
- `sign()`, `refuse()`, `terminate()` and `reopen()` lock the row inside their
  transaction, refresh the object and ask `denyReason()` again
  (`lockedGuard()`): of two requests that read the same unsigned contract the
  second sees the first signature and needs the confirmation.

Each method is one transaction, saves through the model (`save()`, so the
model events run) and writes a feed entry:

| Method | Effect |
|---|---|
| `markSent($contract, $data)` | a record that a person sent the contract (nothing is sent): a `CmsContractSend` row, the summary, a file with role `sent`; by mail and on paper it needs a file, through ЭДО the operator and the document number (below); `storage_file_id` of another contract is refused (`FOREIGN_FILE_ERROR`), in the window as a field error |
| `attach($contract, $tokens, $role)` | «Прикрепить файл» of the card: files with a role (`draft` by default) and the feed entry `contract_file`; allowed to whoever may edit the contract (`ACTION_ATTACH` answers as `ACTION_UPDATE`) |
| `signOur()` / `signParty()` | the date, a file (`signed_our`, `signed_both`, or `scan` for a copy signed only by the other side); both signatures turn a draft into `active`, `start_at` defaults to the day of the second one; the second one is refused without a confirmation (below); `$edo` (operator, document number) records a sending through ЭДО in the same transaction as that confirmation |
| `refuse($contract, $at, $side, $endsAt)` | `refusal`; `ends_at_planned` defaults to `end_at`, a contract without a term needs the date |
| `terminate($contract, $at, $reason)` | `terminated`; draft children are closed with it, signed ones are not touched |
| `reopen($contract)` | administrator only: back to `draft`, signatures, refusal, termination and the snapshot are cleared, the history of sendings stays. A draft is «уже в работе» — except a sent one nobody signed: its sending is recalled («A recalled sending» below) |
| `changeParentTerm($addendum, $start, $end)` | only an `addendum`: new dates of the parent and «Срок изменён доп. соглашением №» in its feed; no other term is ever merged. The acting employee must see the parent (`visibleParent()`, `PARENT_HIDDEN_ERROR`): being the responsible of the agreement is not enough — the model rule `validateParentTerm` and the service both ask |

- The ЭДО operator of a sending is a value of the common list
  ([edo-operators.md](edo-operators.md)): `recordSend()` stores it through
  `EdoOperators::normalize()`, the card, the history and the feed show
  `CmsContractSend::$edoOperatorName`. The windows have a select and a name
  field for «Другой» (`ContractActionForm::$edo_operator`,
  `$edo_operator_name`, `edoOperator()`); «the operator and the number» of the
  rules below means a code or the name of another operator.
- The contract itself must be in the CRM before any mark of a sending — by
  any way, ЭДО too — and before any signature (owner's remark 12.12.2026,
  step Д1-15; it narrows the addition of Д1-6 «with ЭДО no file is needed»:
  what ЭДО does not need is the signed copy). «The file of the contract» is
  one function, `CmsContract::hasContractFile()`: a file of the selection
  `sendableFiles()` — the text, the sent file, a signed copy or a scan; not
  «Другое», not a copy made before the sides were changed; the files of the
  form being saved are counted. `contractFileError()` gives
  `CONTRACT_FILE_ERROR` to the form (a contract entered as active), to the
  windows (`ContractActionForm::needsContractFile()`: the files field is
  required while the contract has no file — in the window of a sending
  through ЭДО and in the signature windows too), to the service
  (`recordSend()` through `sentFileError()`, `applySign()` after the files of
  the mark are attached — under the lock) and to the API (the refusal adds
  that the file is attached in the card: the API attaches none). A child
  document needs its own file. A draft is created and edited without one.
  The last file of a contract that was sent or signed is not removed
  (`losesContractFile()`, `CONTRACT_FILE_KEEP_ERROR`, asked again in
  `_saveFormFiles()` before anything is scheduled for removal). A contract
  marked before the rule is not repaired: `lacksContractFile()` — a warning
  in the card, the control list `no_file`
  (`CmsContractQuery::withoutContractFile()`), `has_contract_file` in the
  API. The steps of a draft card start with «Прикрепите текст договора» and
  the next ones are not shown as done without the file.
- A sending names what was sent (owner's decisions 10.12.2026 and
  11.12.2026, step Д1-6; the owner took a mark without a file for a letter
  sent by the CRM). The one rule is `CmsContract::sentFileError($hasNewFiles,
  $storageFileId, $method, $edoOperator, $edoExternalId)`:
  - by mail and on paper — a file: one attached by the mark, a chosen file of
    the contract, or its only file (`defaultSentFileId()`, taken by the window
    in `init()` and by the service); several files are never guessed
    (`SENT_FILE_ERROR`, `SENT_FILE_CHOOSE_ERROR`);
  - through ЭДО — the operator (`CmsContract::isEdoDocument()`): the signed
    document lies at the operator, so no signed copy is asked and no file of
    the mark has to be chosen — but the contract must have its file (above).
    The field «Номер или
    ссылка на документ» (`edo_external_id`, up to
    `CmsContract::edoDocumentMax()` characters — 2000 after m261211_130000)
    is optional (owner's decision 11.12.2026): a number or a link is an
    extra detail and decides nothing. The operator is required on every
    path — with a file of the window, with the only file of the contract
    taken by itself, without files, through the API (step Д1-11): the
    service asks it before any file is attached. Without the operator —
    `SENT_EDO_ERROR`, at the field of the operator
    (`ContractActionForm::edoOperatorField()`: the name when «Другой» is
    chosen). A value that is an http/https link
    (`CmsContractSend::getEdoDocumentUrl()`) is shown as a link in a new
    window; a text uses `getEdoDocumentText()`.
  The file a sending may name comes from one selection —
  `CmsContract::sendableFiles()` / `isSendableFile()`: a file of this
  contract, not «Другое» and not a copy signed before the sides were changed
  (`stale_at`). The file taken by itself, the list of the window and an id
  given by an API call all use it; the history keeps every file with its mark.
  Asked by `ContractActionForm::validateSentFile` and by the service itself
  (`recordSend()`), so an API call cannot bypass it. A sending may have no
  file (ЭДО, or written before the rule): readers do not assume one;
  `CmsContract::edoDocument()` is the latest ЭДО sending that names its
  operator (`CmsContractSend::edoDocumentCondition()`).
- Both signatures need a confirmation (owner's decision 10.12.2026):
  `CmsContract::hasSignProof()` — a file with a role of
  `CmsContractFile::SIGN_PROOF_ROLES` (`signed_both`, `scan`) or a sending
  through ЭДО that names the operator (11.12.2026: the number is no longer a
  condition, so every ЭДО sending with an operator confirms — older ones
  too). `needsSignProof()` is true for the second
  of the two marks and for a new contract entered as `active` at once (main and
  child documents alike); the first signature and a draft need nothing. The
  rule is said in three places because each saves differently: the model rule
  `validateSignProof` (the form and any validated save; it counts `newFiles` /
  `fileRoles` of the same request, so the file and the status come together;
  the text is `CmsContract::SIGN_PROOF_ERROR`), `ContractActionForm::validateSignProof`
  (the window) and `ContractService::sign()` after it attached the files — the
  service saves without validation, so the rule must be asked there
  explicitly. An API tool goes through the form and the service and cannot
  bypass it. A scan attached with the other side's first signature confirms
  ours later.
- A sending and a signature need the requisites of both sides (owner's
  decision 11.12.2026): `CmsContract::requisitesError()` — the contract names
  `contractor_id` and `our_contractor_id` (a snapshot written earlier counts).
  A child document is signed and sent by the sides of its contract: for it
  the actual requisites and the snapshot of the parent are asked — an appendix
  or an agreement of a contract without the requisites of both sides is
  neither signed nor sent (owner's decision 11.12.2026).
  `ContractService::markSent()` and `sign()` ask it (`requisitesGuard()`), so
  the API follows; the texts are `REQUISITES_PARTY_ERROR` /
  `REQUISITES_OUR_ERROR`. It is **not** a part of `denyReason()`: the buttons
  of the card stay, `ContractActionForm::validateAllowed()` says the refusal
  and the window shows it at once. A contract entered as active needs them
  too (the model rule `validateRequisites`).
- Through ЭДО the sending and our signature are one action (owner's decision
  11.12.2026, step Д1-8): at an operator the signature is put when the
  document is sent, there is no stamp and no scan. `markSent()` takes
  `sign_our`: for the method ЭДО it locks the row, records the sending
  (`recordSend()`) and our signature of the same day (`applySign()`, shared
  with `sign()`) in one transaction, with no signed file; the feed gets the
  two ordinary entries. The rules stay where they were:
  - both rights are asked — `ACTION_SENT` and `ACTION_SIGN_OUR`
    (`denyReason()`); without the second the whole mark is refused;
  - another method with `sign_our` is refused (`SIGN_WITH_SEND_ERROR`); a
    contract we have signed already just gets the sending;
  - when the other side signed earlier, this signature is the second one and
    needs the usual confirmation — the ЭДО document of the same mark
    (operator and number) gives it; without it the mark is refused and the
    sending is not left behind.
  `ContractActionForm::$sign_our` is **off** by default: the window of the
  card switches it on when it builds the form (`canSignWithSend()`), an API
  call asks for it explicitly, so existing calls do not start signing.
  `signsWithSend()` is what the form passes on — the mark left on with
  another method in the window is simply not used.
- The window of the second signature gives the confirmation itself
  (11.12.2026): when `ContractActionForm::needsProof()` it shows «Чем
  подтверждается» (`proof`: `PROOF_FILE` — a signed copy or a scan of the
  window, `PROOF_EDO` — `edo_operator` of the same window, `edo_external_id`
  optional). With ЭДО `sign()` records a sending through ЭДО on the day of the
  signature (`recordSend()`: the history row, the summary, the snapshot, the
  feed entry) inside its own transaction, after the row lock, and then asks
  `hasSignProof()` as always — nothing about the rule is special-cased. The
  ЭДО fields are ignored when no confirmation is asked. The window says one
  short line at the field of the chosen confirmation:
  `SIGN_PROOF_WINDOW_ERROR` (no file) or `SIGN_PROOF_EDO_ERROR` (the operator
  or the number is missing).
- The role of a file is set by the action that attaches it and never comes
  from a request (step Д1-11: a project sent as «scan» would confirm the
  signatures). `CmsContract::$newFilesRole` and the role of
  `ContractActionForm` are not safe attributes; `fileRoles` of the form is
  filtered to removals only (`CmsContract::fileRemovals()`), and only files
  the contract had before the save are removed (`_saveFormFiles()` reads them
  before it attaches the new ones). What each action may give:
  «Прикрепить файл» — the text of the contract or «Другое»
  (`ContractService::attach()` refuses any other role), a signature window —
  the signed copy of that signature, «Подписанный экземпляр» of a signed
  contract — `signed_both`, a contract entered as active — its signed copy.
- The confirmation stays: for a contract that is not a draft the form may not
  remove the last confirming file (`CmsContract::losesSignProof()`,
  `SIGN_PROOF_KEEP_ERROR`, the same model rule), and `_saveFormFiles()` asks
  `hasSignProof()` once more after every change of the files — the save is a
  transaction on a row it has just written, so the check sees the final
  state and a refusal rolls everything back. A file of a contract leaves the
  storage only when the removal is final (step Д1-13): code that removes a
  link — the form, a deleted draft — never calls `StorageFile::delete()`
  itself, it calls `contract\ContractFileRemoval::schedule($storageFileId)`.
  The link is a row a rollback brings back; the bytes are not. The file is
  deleted after the commit of the outermost transaction
  (`Connection::EVENT_COMMIT_TRANSACTION` — Yii raises it only there, not for
  a savepoint) and only if no contract links to it at that moment, so a
  nested transaction rolled back inside a committed outer one keeps its
  file; a rollback of the outermost one drops the list; without a
  transaction the file goes at once. The check of the confirmation runs
  before anything is scheduled. To replace the last copy, attach
  the new one by «Подписанный экземпляр» and then remove the old one. An ЭДО
  sending with an operator, or a contract that never had a confirmation
  (entered before the rule) leave the files free; «Вернуть в работу» makes a
  draft and frees them too.
- Every action re-reads the contract under a row lock and asks its rules of
  what is stored (`lockedGuard()` + `requisitesGuard()` inside the
  transaction): the status, the requisites and the file. An object read
  before another request signed or terminated the contract writes nothing —
  a sending, a signature and «Прикрепить файл» alike.
- The status of a stored contract is changed only by the service, `save(false)`
  included: `beforeSave()` refuses a changed status and a new contract entered
  as active without its confirmation and requisites.
  `allowTransition(ContractService $service)` takes the service as its key —
  it is not a lever for other code.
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

## Replacement of a contract

Owner's decision 11.12.2026. `replaces_contract_id` alone changes nothing:
while the new contract is a draft, is sent or waits for its confirmation, the
old one acts as before.

- When the new contract becomes active, `ContractService::applyReplacement()`
  writes `replaced_end_at` of the old one — the day before the start of the
  new one (`start_at`; without it the day the contract became active). It is
  called in the transaction of what made the contract active: the second
  signature (`applySign()`), a contract entered as active at once or the link
  put into an active contract (`CmsContract::afterSave()`; a save of a
  contract is a transaction — `transactions()`). The row of the old contract
  is locked. Only a main contract in `active` / `refusal` is ended; child
  documents take no part.
- The replacement is applied whichever of the two contracts becomes active
  later (step Д1-12). When the old one becomes active while its replacer acts
  already — the replacer was signed first, or the replaced contract was
  returned to work and signed again — `applySign()` calls
  `applyReplacementOf()`: it finds the acting replacer and runs the same
  `applyReplacement()` with all its checks. The date is by the current start
  of the replacer, so a start that has come makes the contract «Заменён» at
  once; both feeds get the usual entries. A draft becomes active only by its
  second signature, and a contract entered as active at once is new — nothing
  refers to it yet. In this order a link that is not within one side is not
  applied and does not stop the signature of the old contract (its signer
  cannot repair a link of another contract). «Вернуть в работу» of a replaced
  contract is therefore not a way around «Отменить замену»: the mark goes
  with the draft and comes back with the second signature.
- The row of a contract under a lock is read by the locking query itself
  (`CmsContract::findLocked()`, `refreshLocked()`): a plain read after
  `SELECT id … FOR UPDATE` comes from the snapshot of a transaction that has
  read before and misses what was committed while it waited.
- The own term of the old contract is never rewritten. The earlier of the two
  acts, so a replacement only shortens: a contract that ends earlier anyway
  stays «Истёк» by its own date, and auto-prolongation goes on until the
  replacement (`prolong()` and the daily selections stop at
  `CmsContractQuery::prolongableCondition()`: replaced on or before the last
  day of the term — nothing to prolong, nothing to tell as expired, no
  reminder of the refusal deadline; `endRefusal()` leaves a contract replaced
  earlier as «Заменён»).
- State `replaced` («Заменён»): the day of the replacement is over and it is
  not later than the contract's own last day. Before that day the contract is
  `active` (or `refusal`) and the card says «Заменяется … с <дата>».
- The acting employee is not asked whether he sees the old contract: the
  replacement was checked when the link was set (`validateReplaces()`), so a
  signature of the new one is never blocked. Nothing is revealed either: the
  feed entries (`contract_replaced` in the old contract, `contract_replaces`
  in the new one) do not name the other contract in their text; its id is in
  the data of the entry (`other_contract_id`) and `ContractLogRenderer` adds
  it as a link only for a viewer who sees it. Texts of refusals and windows
  follow the same rule.
- «Вернуть в работу» of the new contract does not restore the old one (an
  interpretation of the architecture session, not a separate owner's
  decision): the window warns, the feed of the old contract gets a word
  (`replacementLeft()`), and the same happens when the link is taken away
  from an active contract. The old contract is restored by its own action
  «Отменить замену» — `ContractService::unreplace()`, the hidden action
  `unreplace`, the right of editing the contract; refused while a replacer
  that is not a draft exists (`CmsContract::actingReplacer()`). A reopened
  contract loses its own `replaced_end_at` with its other marks.
- A contract in the state `replaced` has no «Заявлен отказ» and «Расторгнуть»
  (owner's decision 11.12.2026): `denyReason()` answers
  `CmsContract::REPLACED_ERROR` for `refuse` and `terminate`, so the buttons,
  the windows, the service and the API refuse alike. A contract that is only
  to be replaced from a future day still acts and keeps both actions; after
  «Отменить замену» the usual rules return.
- The start of an acting contract that has replaced another one is not
  changed until the replacement is cancelled (owner's decision 11.12.2026):
  the old contract was ended on the day before that start and nothing
  recalculates it. `CmsContract::startChangeError()` is the one rule — the
  rule of `start_at` in the form and the API, `beforeSave()` past the rules,
  and `changeParentTerm()` / `validateParentTerm` for an agreement of the term
  (`REPLACER_START_ERROR` says what to do: return the contract to work, cancel
  the replacement in the old contract, sign again). The end of the term is
  changed as before.
- A replacement is within one side — the company, or the person client of a
  contract without a company — one site and between main contracts
  (`CmsContract::replaceableBy()`; the kind may differ). It is the integrity
  of the link, asked whoever sees the other contract and without naming it:
  when the link is set; when the side of a contract changes — the outgoing
  link (`REPLACES_SIDE_ERROR`) and the incoming one (`REPLACED_SIDE_ERROR`: a
  contract another one replaces keeps its side); and once more under the lock
  in `applyReplacement()`, where a broken link stops what made the new
  contract active (`REPLACEMENT_BROKEN_ERROR`) — a contract of one client
  never ends a contract of another.
- One replacer per contract is also a unique index on the non-empty
  `replaces_contract_id` (m261211_140000, refused while the data has
  conflicts): two drafts saved at once cannot both keep the link;
  `CmsContract::save()` turns the refusal of the database into the error of
  the field.
- A database without the columns of this step does not pass the dependent
  transitions halfway: a change of a side of a contract with signed copies or
  sendings and the activation of a replacing contract are refused with
  `CmsContract::NOT_MIGRATED_ERROR`. Everything else works without them.
- `replaced_end_at` is a service attribute (`serviceAttributes()`): only the
  service writes it. The column came after the tables — read it through
  `CmsContract::hasColumn('replaced_end_at')` / `getReplacedLastDay()`.

## Confirmations after a change of the sides

Owner's decision 11.12.2026. After «Вернуть в работу» the sides may be
corrected. If a side changed — the company, the person client, or filled
requisites of either side (`CmsContract::sidesChanged()`) — the earlier
confirmations were with other sides:

- `ContractService::resetProofs()` (called from `afterSave()`, so the form,
  the service and the API share it) marks every signed copy and scan and
  every sending of the contract with `stale_at`. Nothing is removed: the card
  and the API show them with the mark «до смены сторон» (`isStale`, `stale`).
- `hasSignProof()`, `edoDocument()`, `hasEdoSend()`, the summary of the
  sending and the control list «Нет нашего экземпляра» count only what
  `CmsContractFile::actualCondition()` / `CmsContractSend::actualCondition()`
  leave. The second signature therefore needs a new copy or a new ЭДО
  document; `BillContracts::isBasis()` uses the same `hasSignProof()`. The
  summary `sent_at` / `send_method` is cleared: the contract with the new
  side has not been sent.
- Requisites put into an empty field are a completion, not a change (the rule
  of step Д1-8): nothing is marked. Without a change of the sides (the term or
  the subject was corrected) the confirmation acts as before.
- Any new code that reads the files or the sendings of a contract as a proof
  adds `actualCondition()`; code that only lists them shows the mark.

## A recalled sending

Owner's decision 13.12.2026 (step Д2-2а). A contract marked as sent that has
**no** signature — neither ours nor of the other side — may be returned to
work; with a signature of either side the rule of Д1 stays (a draft is «уже
в работе»).

- `ContractService::recallsSend($contract)` is the one rule: a draft, no
  `signed_our_at` and no `signed_party_at`, `sent_at` or an actual sending,
  and the column `cms_contract_send.recalled_at` exists (m261213_160000 —
  without it the rule is off). `denyReason(ACTION_REOPEN)` asks it, so the
  card, the window and the API (`cms_contract_action` `reopen`) follow
  without a way of their own. Still an administrator only.
- `reopen()` then marks every actual sending with `recalled_at`, clears the
  summary `sent_at` / `send_method` and the snapshot, and writes the feed
  entry `contract_send_recalled` («Отправка договора отозвана») instead of
  `contract_reopened`. Its text names neither the number nor a side. The row
  of the sending stays with its date, way, recipient and file; a new sending
  after the return is a new row.
- `CmsContractSend::actualCondition()` leaves a recalled sending out, as a
  stale one: it is not the summary, not a confirmation of a signature
  (`hasSignProof()`), not «the document at the operator» (`hasEdoSend()`,
  `edoDocument()`), and the contract leaves the control list «Отправлены, не
  подписаны» and its reminders. The card shows the row with the mark
  «отозвана» (`isRecalled`), the API gives `recalled` in `sends`.
- Through ЭДО with «Подписан нами при отправке» our signature is there: that
  is not this case. A contract signed by both and returned by the rule of Д1
  keeps its sendings and `sent_at` — being then a sent draft without
  signatures, it may be returned once more, and that recalls them.
- Nothing is told to the other side: the window says so.
- A generated file the recalled sending names stays as the sent file when
  the contract is generated anew
  ([crm-contract-templates.md](crm-contract-templates.md)).

## Hidden records in forms, feeds and answers

A related record the employee does not see is not named — and not carried
either (step Д1-11):

- a form never holds the id of a hidden record in an `input` or an `option`.
  The form of a stored child document does not post `parent_id` (it never
  changes — the model keeps it); the window «Договор услуги» shows a hidden
  current contract as the value `AdminCmsDealController::CONTRACT_KEEP`
  («оставить текущий»), resolved on the server and accepted only for a service
  that really has a hidden contract. A value from the request that names a
  record outside what the form may offer is dropped before the fields are
  built — on a dynamic POST reload too (`partyContractorOptions()`);
- the text of a feed entry holds the fact and the dates; the other record is
  in the data (`other_contract_id`, `addendum_id`) and the renderer adds it as
  a link for a viewer who sees it. «Срок договора изменён» does not name the
  agreement (m261211_150000 took the number out of the stored texts);
- a column or a JSON that stores numbers of related records is filtered for
  every serialization: `ShopBill::fields()` drops `contract_basis`, and the
  basis stored in a document (`document_data.upd.base_document_number`, the
  list `base_documents`, `waybill.base_document`) is given through
  `BillContracts::documentDataFor()` — to an employee who does not see a
  contract of the document it comes without the number
  (`contract_basis_hidden`), in the API and in the form of the document alike;
  a form that does not send the basis keeps the stored one. Printing and XML
  print the contract as before;
- `crm-leak-audit.php` looks for the numbers, for links to the cards and for
  the ids in `input` / `option` values of the fields that name such records,
  also inside a JSON answer, and reads the whole nested answer of a tool.
  A check of a list proves itself: the same call under the administrator must
  return the control record, otherwise the place counts as not checked — a
  filter that selects nothing (`model_code` of `cms_log` is the class of the
  record, not a short code) looked like «no leak» until step Д1-12.

## Where the requisites of a contract are kept or copied

The number, the date and the id of a contract are never named to an employee
who does not see the contract (`CmsContractQuery::forManager()`); printing
and XML of a document are the exception. Step Д1-14 went through every place
they leave the row of the contract — check this list at any new output, and
add the new place here and to `crm-leak-audit.php`:

| Place | What is there | Read by | Rule |
|---|---|---|---|
| `shop_bill.contract_basis` | id, number, date | card, API | `BillContracts::cardBasis()`; never raw: `ShopBill::fields()`, `recordData()`; not searched (`ShopBillQuery::search()`), not a grid column (`gridAutoColumnsExcluded()`), not journalled (`no_log_fields`) |
| `shop_document.document_data` (the basis, `basis_source`) | number, date, ids | form, card, API | `BillContracts::documentDataFor()` by the stored sources; `ShopDocument::fields()` drops the key |
| journal of a document (`cms_log`) | — | feed, `cms_log_*` | the contract basis and the sources are not written at all (`ShopDocument::documentDataForLog()`, a fact «Основание-договор: изменено»); m261211_190000 cleaned the stored entries |
| `cms_deal.cms_contract_id` | id | card, list, form, API | `seesContract()`, `CONTRACT_KEEP`, `recordData()` masks it; not an automatic column |
| journal of a service | — | feed, `cms_log_*` | no id: `no_log_fields` + the fact «Договор: указан / не указан / указан другой» (`CmsDeal::contractChangeForLog()`); m261211_200000 |
| `cms_contract.parent_id`, `replaces_contract_id` | ids | card, API, list | `visible*()`; `no_log_fields`; not automatic columns; m261211_200000 took them out of older entries |
| marks of a contract (`ContractFeed`) | `sub_model_as_text`, the text, `other_contract_id`, `addendum_id` | client feed, contract card, `cms_log_*`, `cms_company_timeline_get`, `cms_crm_history_get` | `CmsLogFeedVisibilityInterface` in `feedCondition()`, `journalCondition()` and `feedReadCondition()`; `ContractLogRenderer::visibleContract()`; `CmsActivityService::entryData()` |
| snapshot of the requisites in `cms_contract` (the sides, since Д2-1 their signers and e-mails for documents) | requisites of the sides, not of the contract | contract card, `cms_contract_get` | seen with the contract (`forManager()`); written only by the service |
| notifications of the daily job | the contract as a label, the text of «не подписан» | bell, deliveries | sent to who sees the contract at that moment; not asked again later (open, below) |
| files of a contract | names with the number | card, storage list, API | `CmsContractFile::storageFileDenied()` / `storageListCondition()`; the storage itself is public by address until the private storage |
| printing, PDF, XML | number, date | print | allowed; rendered per request, nothing is stored |
| `cms_contract.template_data`, `generation_error` (Д2-2) | the values of the marks: number, date, requisites of the sides | the generator only | never an answer of a card, a form or the API; not safe attributes, not grid columns, not journalled (`CmsContract::generationAttributes()`) |
| the state of the generation (`generation-state`, the window `generate`) | status, the text of an error | contract card | actions of the contract through `ManagerScopedModel`: a hidden contract is 404 |
| the generated file | the number in its name and text | card, storage list, API | a file of the contract: the same rules as any other one |
| the feed entry of a generation | the template and the edition | client feed, contract card | a mark of the contract (`ContractFeed`): the same rule as the other marks; no number in the text |
| the next number of a kind (Д2-3): the hint of the forms, «будет присвоен …», the button «Присвоить номер …» | one number of the kind — not a number of any contract | the full and the short form, the card, the window of the generation | to who creates or edits a contract of the kind; the counter itself is no record (no list, no journal, no API) |
| a repeat of a typed number | yes or no | the full form | `hasNumberDuplicate()` asks all contracts and names none |
| the short form `quick` | the client, his requisites | the card of a company or a client | the client through `forManager()`: a hidden one is not named, his requisites are not offered, nothing is created |
| `assign-number` | the number given | the card, the window of the generation | an action of the contract through `ManagerScopedModel`: a hidden contract is 404, POST only |
| `refresh-dadata` of a contractor (Д2-2в) | the labels and the values of the fields it filled | the card and the form of the requisites | the right of the section and `CrmAccess::canEditContractor()` (our requisites — the administrator); refused before DaData is asked, POST only |
| the additional fields of a contract (Д2-3а) | the names of the fields of its kind and their values | the card and the form of the contract, the window of the generation («чего не хватает»), the journal entry of the contract, the generated file and `template_data` | data of the contract: the same pages and actions, a hidden contract is 404; the values are in `cms_contract_property` — no column, list or search of the contracts has them; the API tools give no key of their own |
| the PDF of a generated file (Д2-4): the preview (`file` with `inline=1`), the download, «Сформировать PDF» (`pdf`), the reason of a refusal | the text of the contract; a reason in words, never a technical text | the card of the contract | actions of the contract through `ManagerScopedModel`: a hidden contract is 404; the PDF is a file of the contract — the storage rules of `CmsContractFile::storageFileDenied()` / `storageListCondition()`; inline only for a PDF the CRM made |
| the fields of a kind (`admin-cms-contract-type-property`, the tab `properties` of a kind) | the names, the codes and the settings of the fields, no value of a contract | the section of the kinds | administrators; a field is written with `CmsContractTemplate::PERMISSION` |
| the file of a template edition | the text of the template, no contract | templates section, `template-file` | `CmsContractTemplate::PERMISSION`, or an employee of the contracts section for an active template; the storage rules through `CmsContractFile::storageFileDenied()`; the API storage tools ask `CmsContractTemplateVersion` themselves |

Mechanisms to reuse instead of a filter of one's own:

- a part of a journalled value that names another record:
  `CmsLogBehavior::$log_value_filters` (applied to the new and the former
  value before they are compared) and `$log_extra_changes` (a fact without
  values, asked also when nothing else changed);
- a service column or an id that must not become a grid column or reach the
  export: `gridAutoColumnsExcluded()` of the model (`GridView`);
- a search over all columns (`CmsActiveQuery::search()`) reads service
  columns too — a query of a model with such a column overrides it;
- a feed read outside a card: `CrmAccess::feedReadCondition()` (the limit of
  the card plus the entries of other records only for records the employee
  sees) — `cms_crm_history_get`.

Open, named and not changed: a notification about a contract keeps the label
of the contract for an employee who has lost the access since it was sent;
the public print of a document by its code works for a draft too.

## Errors in the action windows

The windows of the actions are `BackendModelUpdateAction` over
`ContractActionForm`. The shell (`cms-backend`: `actions/views/model-update.php`
prints `errorSummary` above the fields and again under the buttons;
`widgets/ActiveFormAjaxBackend` puts `.sx-form-submit-error` beside the save
button) is made for long forms. A short window would show one refusal four
times, so `AdminCmsContractController::actionFields()` registers for every
action window: CSS that hides the second summary and puts the line under the
button, and the script that cuts that line to «Не удалось сохранить: исправьте
отмеченное поле.» when every error is shown at a visible field. One summary
above, the text at the field. The shell itself is not changed from here.

## Snapshot of requisites

`skeeks\cms\traits\ContractorSnapshotTrait`: columns `<prefix>_type`, `_name`,
`_full_name`, `_inn`, `_kpp`, `_ogrn`, `_registration_date`, `_address`,
`_mailing_postcode` — the set of `cms-shop`
`ShopDocument::fillContractorSnapshot()`. The contract uses the prefixes
`our_contractor` and `contractor`.

- `ensureSnapshot()` fixes both sides once — at the first sending or
  signature, and at the insert of a contract entered as `active` (it is a
  signed one); later marks and edits do not rewrite it. Read through
  `getOurRequisites()` / `getPartyRequisites()` («the snapshot, otherwise the
  live contractor», `is_snapshot` tells which).
- The requisites of the sides are put by the model, not typed every time
  (`beforeValidate()`, so the form, the service and the API alike): the only
  requisites of the chosen side (`partyContractorIds()`) and our default ones
  (`defaultOurContractorId()`). Several requisites of the side need a choice
  (`REQUISITES_CHOOSE_ERROR` at the field); a side without requisites may
  have a draft — the form and the card warn with a link to the client.
- Filling an empty value is not a change of the sides: a contract with a
  snapshot (or with child documents) whose `contractor_id` or
  `our_contractor_id` is empty — sent before the requisites were asked for —
  can be completed, `beforeSave()` then writes the missing side of the
  snapshot and leaves the other side and `snapshot_at` alone; the form keeps
  only the empty select open. A filled value is never changed or emptied.
- With a snapshot, or with child documents, the side and the contractors of a
  main contract cannot be changed (`validateSide`); with linked services the
  side cannot (a service is provided to the client of its contract). When the
  side of a draft changes, an unchanged `contractor_id` is checked again — it
  belongs to the previous side.
- `ShopBill` and `ShopDocument` keep their own code; moving them to the trait
  is a separate task.
- The snapshot also keeps the signer and the e-mails for documents of both
  sides (step Д2-1, m261213_100000): `_signer_name`, `_signer_name_genitive`,
  `_signer_position`, `_signer_position_genitive`, `_signer_basis`,
  `_doc_emails` (`contractorSnapshotSignerFields()`), fixed and cleared with
  the rest. The set is extended only when every column of both prefixes
  exists (`CmsContract::contractorSnapshotHasSigner()`): a database without
  them, or a migration stopped halfway, keeps the snapshot of Д1. A snapshot
  written before has them empty and is read as before — an empty signer is
  not looked up at the live contractor. The marks of Д1 do not ask for a
  signer: «what is missing» is asked before a contract is generated from a
  template (Д2-2).
- The gender of the signer (`_signer_gender`, step Д2-2а, m261213_160000) is
  one more field of the same snapshot, with a readiness of its own
  (`contractorSnapshotHasSignerGender()`: both columns, and the signer
  itself is kept); `contractorSnapshotSignerBaseFields()` are the six fields
  of Д2-1. A snapshot written before has it empty — «не указан».

## Numbers

Step Д2-3 (owner's decision 13.12.2026: `{prefix}-{year}-{n}`, reset by the
year; verified 2026-12-14 on the skeeks.com Windows stand, the short form —
also in a browser). `contract\ContractNumbering` (through the container) is
the one place of the rules.

- The kind keeps the format: `cms_contract_type.number_format` (empty —
  `ContractNumbering::FORMAT_DEFAULT`), `number_prefix`, `number_reset`
  (`year` by default, `none` — one count for all years). Placeholders:
  `{prefix}`, `{year}`, `{yy}`, `{n}`, `{n:4}` (padded with zeros to the
  length 1–9; a longer count is not cut). An empty prefix leaves with the
  separator after it («2026-1», not «-2026-1»). `formatError()` — exactly one
  `{n}`, no unknown placeholder, no stray brace; asked by the rule of the
  kind. The numbering of a kind is set by who manages templates
  (`CmsContractTemplate::canManage()`).
- `cms_contract_counter` (m261214_100000): the last number given, one row
  per kind, our requisites (0 — a contract without them) and year (0 — no
  reset). The three are the primary key, there is no surrogate id and no
  model: nothing can list or journal a counter. The year is the one of
  `contract_date` (`yearOf()`); a contract without a date — the current year.
- `assign($contract)` gives the next free number inside the transaction of
  its caller: `INSERT … ON DUPLICATE KEY UPDATE value = value + 1` makes or
  moves the row and leaves it locked until the commit — a second creation
  waits there. A number some contract already has is passed over. A rollback
  spends no number; a removed draft does not give its number back.
- **Who is numbered by the CRM** — `isAuto()`: a new contract whose kind (and
  `child_kind`) has a template offered to it
  (`CmsContractTemplate::forContract()`). `CmsContract::beforeSave()` calls
  `assign()` for such an insert with an empty number, so the short form, the
  full form and the API share it and the number is in the same transaction
  (`CmsContract::transactions()`). Without a template the number is typed by
  a person; the forms show `peek()` — a hint that reserves nothing.
- A number typed by hand (at a creation or a correction of a draft) that
  `parse()` reads as a number of the format — the prefix of the kind, the year
  of the contract when the count is reset — moves the counter up to itself
  (`catchUp()`), never down. The counter is never moved back by a correction.
- A repeat: `CmsContract::hasNumberDuplicate()` / `ContractNumbering::isTaken()`
  ask all contracts of the kind and our requisites on purpose and answer yes
  or no — the other contract is never named (the rule of this file).
- Child documents are numbered inside their parent, 1, 2, 3… by their
  `child_kind`: no counter row — the row of the parent is locked
  (`SELECT … FOR UPDATE`) and the next is one above the largest plain number.
- «Присвоить номер» — `ContractService::assignNumber()`
  (`ACTION_ASSIGN_NUMBER`): a draft without a number, under the lock of its
  row. The controller action `assign-number` accepts POST only and is called
  by the standard ajax request of an Action
  (`{url, request: 'ajax', method: 'post'}`) from the card and from the line
  «номер договора» of the window of the generation.
- Without the migration `ContractNumbering::ready()` is false: nothing is
  given or hinted, the kind does not name the fields, a number is typed as in
  Д1.
- Tests that are not about numbers must not depend on the templates somebody
  keeps on a stand: `tests/support/contract-stand.php` puts
  `ContractStandNumbering` into the container (`isAuto()` is off unless
  `ContractStandNumbering::$auto = true`, which `contract-numbering-stand.php`
  sets).

### The short form «Новый договор»

`contract\ContractQuickForm` and the hidden action `quick` of
`AdminCmsContractController` (the button of a company or a client card —
`CrmCardActionsWidget`, the rights are those of `create`): the kind (by
default the one this employee used last), the requisites of the side (the
only ones are chosen), our requisites. `create()` saves a draft through the
model of a contract — every rule of the full form is asked — and then makes
the file from the template of the kind when `ContractGenerator::isOffered()`;
a refusal of that never cancels the creation. A kind without a template
shows the hinted number as a value to correct.

- After «Создать» the window goes on to the card: the action puts the
  address into `afterSaveUrl`, and the form's own script follows it on the
  `ajaxSuccess` of the standard form (the standard reaction to a created
  record only closes the window) after telling the opener
  `model-create` without `submitBtn` — so the page under the window is
  refreshed when the window closes.
- When the file was not made at once and something has to be corrected, the
  address carries `sx-generate=1` and the card opens the window of the
  generation by itself. With background jobs the file is queued and the card
  shows «Файл формируется…».
- «Заполнить вручную» leads to the full form with what is chosen.

## The signer of a contractor and the e-mails for documents

Step Д2-1 — the data a template of a contract is filled with. Columns of
`cms_contractor` (m261213_100000, all optional): `signer_name`,
`signer_name_genitive`, `signer_position`, `signer_position_genitive`,
`signer_basis`, `doc_emails`.

- `CmsContractor::hasSignerColumns()` — all six columns exist; the rules, the
  form block and DaData work only then. Other packages read a field through
  `hasAttribute()`.
- The CRM does not decline (owner's decision 13.12.2026): the genitive is
  typed by the manager. The form offers the nominative as a blank to correct
  (the button «Из именительного»); no code produces a genitive, and an empty
  genitive stays empty.
- `signer_basis` is stored in the genitive, as it is printed after
  «действующего на основании»: «Устава», «доверенности № 5 от 01.02.2026».
- `signer_gender` (step Д2-2а, m261213_160000,
  `CmsContractor::hasSignerGenderColumn()`): `male`, `female` or empty («не
  указан») — a select of the same block. It chooses the word of the phrase:
  `CmsContractor::signerActingWord()` gives «действующей» for `female` and
  «действующего» otherwise (owner's decision 13.12.2026). Nothing guesses it:
  not DaData (its answer has no reliable sign), not the patronymic.
- `doc_emails` — one column, an address per line; `getDocEmailList()` gives
  the list. `validateDocEmails()` takes a comma, a semicolon, a space or a
  new line as separators, lower-cases, drops repeats, checks every address
  and refuses the whole value on a wrong one. The single `email` of a
  contractor is another field.
- DaData (`signerFromDadata()`, `fillSignerFromDadata()`, called by
  `setAttributesFromDadata()` — at the creation and at «актуализировать»):
  the head of an organisation and his position fill only **empty** fields,
  the basis is «Устава»; capitals of DaData are made readable; nothing in the
  genitive; nothing for a sole proprietor (he signs himself —
  `signsHimself()`). A signer the manager named is never replaced, and when
  he is another person the position of the head and «Устава» are not put
  next to his name. The form filled by «Найти и заполнить» gets the same
  values from the answer (`signer` of `dadata-inn`), into empty inputs only.
  «Актуализировать данные» of an existing contractor (step Д2-2в) fills only
  its empty fields, the signer among them — `contractor\DadataRefresh`, see
  `crm-requisites.md`.
- The form block «Подписант и обмен документами» and the card rows are one
  for the requisites of a client and for our own ones:
  `contractor\SignerFields` (`fieldSet()`, `js()`, `dadataJs()`,
  `cardRows()`), used by `AdminCmsContractorController` and
  `AdminCmsContractorOurController`.
- The fields are data of the contractor: shown and edited by the rules of
  its other requisites (the general CRUD of `cms-mcp` gives and takes them by
  the same model rules), journalled as its other fields. They add no place
  with the rules of a contract except the snapshot, which is seen with the
  contract.
- Tests: `contractor-signer.php` (the model, the e-mails, DaData, the form
  and the card through the real controller, the API tools),
  `contract-snapshot.php`, `contract-migrations-repeat-stand.php` (every
  interruption point: the readiness equals what the database has).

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
  `our_contractor_id` — one of ours; the kind belongs to the site of the
  contract (`validateType`).
- Related contracts follow the same rule as the contract itself. The parent,
  the child documents, «заменяет» and «заменён» are read for a person only
  through `visibleParent()`, `visibleChildren()`, `visibleReplaces()`,
  `visibleReplacedBy()` (`forManager()` of the viewer; system work without a
  viewer sees all). A card, a form, a list cell and the API name only these;
  about a hidden one they say that it exists — «К основному договору, который
  вам недоступен», «И ещё документов, недоступных вам: N» — with no number, no
  id and no link. For the same reason `parent_id` and `replaces_contract_id`
  are in `no_log_fields` of the feed, and «Последний номер этого вида»
  (`lastNumberOfType()`) is taken from the contracts the employee sees.
  `hasNumberDuplicate()` stays a check over all contracts on purpose (a number
  must not repeat whoever sees the other one): it answers only yes or no.
- A replacement is one chain (`validateReplaces`): a contract is replaced by
  one contract, never by itself or by a contract it replaced (a cycle). When
  the replaced contract ends — «Replacement of a contract» above.
- Deleting: `CmsContract::deleteError()` — only a draft without children (and
  without services once `cms_deal.cms_contract_id` exists), and only its
  author or an administrator (`ContractService::ACTION_DELETE`). The model
  refuses in `EVENT_BEFORE_DELETE` too and removes the storage files of the
  contract after it.
- Files of a contract follow the access to the contract
  ([resumable-file-uploads.md](resumable-file-uploads.md), «Private files»):
  - the download is the action `file` of `AdminCmsContractController`
    (`pk` — the contract through `ManagerScopedModel`, `file` — a storage file
    attached to it or named by its sending; `sendFile()` of `rootSrc`, always
    as a download). `AdminCmsContractController::fileUrl()` is the one address
    the card, the form and the API give; `src` / `absoluteSrc` and the generic
    `admin-storage-files/download` are never rendered for these files, and that
    generic download refuses a file whose contracts the employee does not see
    (`CmsContractFile::storageFileDenied()`);
  - a file of a contract is removed only by the form of the contract:
    `CmsContractFile::onStorageFileDelete()` listens to
    `StorageFile::EVENT_BEFORE_STORAGE_DELETE` and refuses with a
    `UserException`, the key `cms_contract_file.storage_file_id` is `RESTRICT`
    (migration `m261210_140000` corrects a database where it was `CASCADE`).
    The model removes the link first, so its own removals pass;
  - the form attaches new files before it removes the old ones
    (`_saveFormFiles`): a save that fails in the storage leaves the old
    confirmation in place;
  - the common list of the storage (`AdminStorageFilesController`) gives the
    address and the preview of a file, so it follows the same rule:
    `CmsContractFile::storageListCondition()` leaves out the files of the
    contracts the employee does not see;
  - the bytes still lie in the public cluster (the storage has no private
    one): whoever knows the storage path reaches the file. Closing that is a
    storage decision, not a contract one.
- «Виды договоров» (`AdminCmsContractTypeController`) — administrators; a
  kind with contracts is switched off, not deleted.

## Feed

- Changes of the contract itself: `CmsLogBehavior` + `HasLogTrait`; the marks
  and the snapshot are in `no_log_fields`.
- Marks: `contract\ContractFeed::write()` — one log type per mark
  (`contract_sent`, `contract_signed_our`, `contract_signed_party`,
  `contract_refusal`, `contract_terminated`, `contract_reopened`,
  `contract_send_recalled` (a sent contract nobody signed was returned),
  `contract_term_changed`, `contract_prolonged`, and `contract_file` for files
  attached from the card), registered in `Skeeks::bootstrap()` as labels
  (`logTypes`), a renderer (`log\ContractLogRenderer`) and activity types. An
  entry is written to the feed of the **client** (the company or the person)
  with the contract as the sub-record (`sub_model_code`, `sub_model_id`), so it
  is seen in the client card; `CmsContract::getLogs()` adds the entries whose
  sub-record is the contract, so the contract card shows them too.
- The renderer implements `CmsLogFeedVisibilityInterface`: a limited client
  feed shows only the marks of contracts in `forManager($user)`.
- The journal read without a card (the API tools `cms_log_list`,
  `cms_log_get`, `cms_log_stats`) gives a mark of a contract only to who sees
  the contract — `CrmAccess::journalCondition()`, the one rule of the journal
  across records ([crm-access-levels.md](crm-access-levels.md)); an entry
  outside it is answered as a missing one.
- The data of an entry is filtered too: `other_contract_id` and `addendum_id`
  of a contract the employee does not see are not given by the API
  (`CmsActivityService::entryData()`), like `replaces_contract_id` and
  `parent_id` of the contract tools.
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
- The card of a draft shows three steps (file → sent → signatures), each
  marked done from the contract itself (`contractFiles`, `sent_at`, the two
  signature marks); a child document says «документ». A contract without
  files that has `edoDocument()` shows the first step done as «Документ в ЭДО:
  оператор № …» — the document is at the operator, not missing. The styles are in the
  card view, no section-wide asset. Until Д2 nothing is sent from the CRM, and
  the card says so: the window «Отметить отправку» starts with that note, its
  button has a mark icon (not a paper plane), and the block «Файлы» has
  «Прикрепить файл» — the hidden action `attach` (`ContractActionForm` with
  `role`), so a file never needs the form of the contract.
- The files field of an action window is an `HtmlBlock`, not an `ActiveField`:
  `actionFields()` puts the error of `files` under the field from the
  `data.validation` of the AJAX answer. The shell repeats every error at the
  save button; when each error is shown at a visible field the same script
  cuts that line to «Не удалось сохранить: исправьте отмеченное поле», so a
  text is read once. An error of an `ActiveField` is also listed by the
  standard error summary of the form. A permanent hint never repeats the
  error; the hints of the sending window follow the chosen method
  (`data-sx-send-need`).
- `notice_days` and `remind_days`: zero is a value («отказ — до последнего дня
  срока», «напомнить в последний день»), only an empty field is «not set».
- The form: «Компания / Клиент» are two selects with fixed ids, both always
  rendered ([entity-search.md](entity-search.md)); the kind of a new contract
  reloads the form and `applyTypeDefaults()` replaces the term and the
  prolongation; the number is typed by hand with the hint «Последний номер
  этого вида» and a warning (not a refusal) for a repeated one.
- The kind of a file is set by the action, a person never chooses it (owner's
  decision 11.12.2026, step Д1-7; the roles in the database, the rules of the
  confirmation and of a sending, and the API are unchanged):
  - what a person sees is the kind, not the role —
    `CmsContractFile::kindName()`: `draft` and `sent` are «Договор»,
    `signed_both` and `scan` are «Подписанный экземпляр», `signed_our` is
    «Подписанный экземпляр (только нами)», `other` and any unknown role are
    «Другое». The card groups by it (`CmsContract::getFilesByKind()`); a role
    list (`roles()`, `roleName()`) is for the API and code, not for a screen;
  - a regular upload — the form of the contract and «Прикрепить файл» of the
    card — is the text of the contract (`draft`). The only choice is the
    checkbox «Это не текст договора» (`CmsContract::$newFilesOther`,
    `ContractActionForm::$other`) → `other`;
  - a signed copy comes from an action: the windows of the signatures (the
    role by which signature it is), the form of a contract entered as active
    at once (`newFilesResolvedRole()` gives `signed_both` — that file is its
    confirmation), and, once both sides have signed and those windows are
    gone, «Подписанный экземпляр» of the card (`ContractService::attachSigned()`,
    `ACTION_ATTACH_SIGNED`; refused for a draft). Without the last one the
    list «Нет нашего экземпляра» and a replacement of the only scan had no way
    to be resolved;
  - `other` is not what is sent: `CmsContract::sendableFiles()` leaves it out
    of `defaultSentFileId()`, of «several files» in `sentFileError()` and of
    the select of the sending window.
- Files of the form (owner's decision 10.12.2026 — one field, not one per
  role): a single `AttachmentsInputWidget` posts tokens as
  `CmsContract[newFiles][]`; attached files are listed with their kind and a
  remove button that writes `CmsContract::FILE_DELETE` into the hidden
  `CmsContract[fileRoles][<storage file id>]` (empty — the file stays; the
  file is removed when the form is saved, a second click takes the mark back).
  `fileRoles` still accepts a role from code. The model applies both in its
  after-save handler and touches only files of the contract — not
  `HasStorageFileMulti`, which cannot set a role on the link row
  ([form-attachments.md](form-attachments.md)). The rule of the last
  confirmation (`losesSignProof()`) answers a removal as before.
- The field always posts an empty value too (`<name>=''`): a form model that
  takes its tokens turns the value into a list with a `filter` rule before
  anything reads it (a mark without a file was a 500 otherwise).
- An additional agreement has the optional block «Изменить срок основного
  договора» (`parentStartAt`, `parentEndAt`), applied after the save by
  `changeParentTerm()`.

## The contract of a service

`cms_deal.cms_contract_id` (migration `m261210_120000`, foreign key with
`SET NULL`): a service (`CmsDeal`) points to the contract it is provided under;
`CmsDeal::getContract()`, `CmsContract::getDeals()`.

- The column comes with a later migration than the code: every reader —
  rules, form fields, card rows, queries, other packages — asks
  `CmsDeal::hasContractColumn()` first (it also requires the contract tables);
  `cms-shop` and `cms-mcp` read the attribute the same way
  ([package-migrations.md](package-migrations.md), «New columns read by other
  packages»).
- The rule is `CmsDeal::validateContract()`: the contract exists, is a main one
  (not an appendix or an agreement) and has the side of the service —
  `CmsDeal::contractSide()`: the company of the service, and only for a service
  without a company its person. The match with the client is checked on every
  save, so a service moved to another client is refused until its contract is
  changed or removed. An employee who changes the link gets one answer
  (`CmsDeal::CONTRACT_UNAVAILABLE_ERROR`) for a contract that does not exist,
  is hidden, belongs to another client or is a child document — availability
  is asked first, the exact reasons are told only to an administrator and for
  an unchanged link. Any status of the contract may be linked (a service often
  starts while the contract is being signed); «only an acting signed contract»
  is the rule of the consumer that prints a basis, not of the link.
- What an employee may choose is `CmsDeal::availableContracts($user)`:
  `CmsContractQuery::forManager()` + `main()` + the side, and for a
  non-administrator a draft only when it is his own (author or responsible) or
  already linked. It is asked only when the link changes, so a colleague can
  edit a service linked by someone else. The form field, the card window and an
  API tool take their lists from this one method.
- A contract the employee does not see is never named: the list column says
  «Указан, вам недоступен», the card «Договор указан», the form replaces the
  field with a note, the window keeps it as an unnamed chosen option (saving the
  window must not unlink it), the error of a refused choice does not quote it.
  For the same reason `cms_contract_id` is **not** in the `relation_map` of the
  service's `CmsLogBehavior`: the feed of a service is read by employees who may
  not see the contract, so a change is logged by the id.
- The contract card counts all services and lists only those in
  `CmsDealQuery::forManager()` («И ещё услуг, недоступных вам: N»); a contract
  with services is not deleted (`CmsContract::deleteError()`).
- Interface: the field «Договор» in the block «Клиент» of the service form — an
  `AjaxSelectModel` whose `ajax.data` sends the visible client input, as
  `LeadLinkField` does ([entity-search.md](entity-search.md)); the third card of
  «Участники» with «Выбрать» / «Изменить» opening the hidden action `contract`
  — a `BackendModelUpdateAction` over a `DynamicModel` whose inline rule calls
  `$deal->validate(['cms_contract_id'])` and whose `beforeSave` saves only that
  attribute, so unrelated fields of an old service cannot block the link. Yii
  binds an inline rule closure to the form model: it cannot be `static` and
  must take the record through `use`, not through `$this`.

## The basis of a bill and a document

A bill and a document have no link to a contract. `cms-shop`
`contract\BillContracts` derives it from services (the code of the package is
described in `cms-shop/AGENTS.md`):

- the contract of a bill row is the contract of its service
  (`ShopBillItem.cms_deal_id`); a row without a service takes the contract of
  the only service of the bill, or the one contract all services of the bill
  share. Rows without services under different contracts have none;
- only services and contracts of the client of the bill or the document count
  (`BillContracts::dealOfClient()`: the same company, and for a record without
  a company the same person and a service without a company). A service of
  another client — linked to the bill or named by a row — gives the row
  neither a service nor a contract, so a bill of one company never prints a
  contract of another. Writing asks the same: `ShopBill` refuses such a row
  (`billItemsData`), `ShopBillItem::validateDeal` refuses it on its own save;
- only `BillContracts::isBasis()` is printed as «Договор №… от …»: the shown
  state is `STATE_ACTIVE` or `STATE_REFUSAL` (a contract in a refusal acts
  until its last day inclusive — owner's decision 11.12.2026; the next day it
  is `expired`) and the signatures of both sides are confirmed — the one rule
  of the signature mark, `hasSignProof()` (an old contract entered as active
  with a scan has no marks; a contract with both marks whose confirmation is
  gone is not a basis; a replaced contract is not a basis). Any other consumer
  that prints or exports a basis asks this method instead of repeating the
  condition;
- one contract for every row replaces the bill as the basis; several, or a
  contract not for every row, print a list and never a split by rows;
- the basis is written into the bill when it is issued (owner's decision
  11.12.2026): `BillContracts::fix()` after the insert of a `ShopBill` stores
  `shop_bill.contract_basis` (JSON: when, a fingerprint of the composition,
  the kind, and per contract its id, name, number, date) — an empty basis too,
  so a bill issued before the contract was signed stays with the basis «счёт».
  The print and everything made from the bill read `BillContracts::billBasis()`
  (the record, else the live state), never `rows()` directly: a later refusal,
  termination, replacement, «Вернуть в работу» or another contract of the
  service does not change an issued bill;
- the record is computed again automatically only when what the basis
  depends on changes (owner's decision 11.12.2026, step Д1-12): the client of
  the bill, the services of the bill, the service of a row — a row with a
  service added or removed too. That is all `BillContracts::signature()`
  holds (`SIGNATURE_VERSION` 2). The name, quantity, price, amount and product
  of a row, the order of rows and rows without a service do not touch the
  record: a typo corrected after a termination keeps the printed basis.
  `fix()` runs after an update of the bill; code that changes the service of a
  row past `save()` calls `fix()` itself, as the card action «Распределение по
  услугам» does. A recalculation that changed the basis leaves an entry in the
  feed of the bill (`BillContracts::note()`, no contract numbers — the feed is
  read by employees who may not see the contract); one that gave the same
  basis writes nothing;
- a record without a version keeps the earlier signature (whole rows —
  `legacySignature()`). It is moved to the new one without a recalculation
  when the bill has not changed since the record was made (`upgrade()`): by
  m261211_160000 in advance and by `fix()` at the first save. A record whose
  earlier signature does not match is recalculated by the next save, as the
  earlier rule would have done. When a signature formula changes again: a new
  version, the old formula kept for this comparison, and a migration — never
  a recalculation caused by the formula itself. A bill without a record
  (issued before the rule) stays without it and is computed live as before;
- «Обновить основание» of the bill card (`admin-cms-bill/contract-basis`, POST,
  the right of editing the bill; an addition of the architecture session, not
  a separate owner's decision) writes the record again by the current state —
  `BillContracts::refresh()` — with an entry in the feed of the bill that
  names no contract;
- a document and its bills are of one client (step Д1-11):
  `BillContracts::documentBills()` / `billOfClient()` — the basis of a
  document, its rows and the fallback bill come only from bills of its own
  client, so a bill of another company found in its links gives nothing. A new
  link of that kind is refused when it is written
  (`ShopDocument::validateBillsClient`, `ShopDocumentItem::validateSourceBill`,
  `BILL_CLIENT_ERROR`); links already stored are neither repaired nor removed;
- a document made from a bill takes the basis of the bill (`billBasis()` in
  `dataFromBill()`, `documentBasis()` for a document without stored basis
  fields), stores it (`document_data`) and is not recalculated when the
  contract ends; a manual edit of the basis fields of a document wins;
- the document stores the sources of that basis too (step Д1-13): the
  service key `document_data.basis_source` (`BillContracts::SOURCE_KEY`,
  `documentSource()`) with an explicit state (step Д1-14) — `known` (the list
  of contract ids), `manual` (no contracts: the basis was typed by hand, or
  the document has no contract basis), `unknown` (an older document whose
  contract was not found). An empty list alone means nothing: a contract may
  have no number, and a match by the number then finds nobody. At the insert
  the contracts of the basis of the bills are carried over by their ids from
  the record of the bill, not recognised by the number; what was typed by
  hand is matched only against contracts the acting employee sees (a guess
  of a hidden number is neither stored nor confirmed). m261211_180000 gives
  the state to documents written before, and a list of ids kept by an
  earlier format is accepted only when its contracts cover every stored row
  of the basis (`BillContracts::confirmedSource()`): step Д1-13 kept a
  partial match too, so a basis of two contracts could keep one id — and an
  employee who sees that one contract would get both rows. Not confirmed —
  `unknown`. m261211_210000 re-checks what was already marked `known`. A
  migration of a stored access rule never promotes a partial record to a
  complete one.
- the source follows the text of the basis at every save, not only at the
  creation (step Д1-16): `ShopDocument::basisSourceFor()` is the one rule of
  an insert and an update. When the contract basis of a stored document
  changes (`storedContractBasis()` of the old and the new data differ), the
  source is computed again by the current text; when it does not, the source
  stays whatever it was (`unknown` too). The candidates are the earlier
  sources of the document (established already, whoever sees them) and the
  contracts of its bills, services and client the editor sees
  (`contractCandidates()`, `visibleCandidates()`); a source whose requisites
  left the basis leaves the list, a basis that names no contract is
  `manual`. Without this a basis «Счёт» corrected to «Договор № …» stayed
  `manual` and was given to everybody. A rule that guards a stored value by
  what produced it must run wherever that value can be written. m261211_220000
  re-checks the documents saved before (a full match with a contract of the
  client — `known`, otherwise the text stays manual). A basis hidden from the
  editor is not sent by the form or the API and so is not changed by him. The access to the stored
  number and date is asked of these contracts, not of the bills and services
  the document has now — a service may be moved to another contract and the
  basis of the bill refreshed after the document was issued
  (`documentDataFor()`; `documentContractIds()` only tells what the document
  relates to now). An empty list is a known «no contracts»: a basis typed by
  hand stays visible. No key is an unknown source (a document older than the
  rule): it is looked for among the current links only when the stored
  number matches a contract there (`storedContractBasis()`,
  `sourceCandidates()`, `matchSource()`), otherwise the basis is named to an
  administrator only. m261211_170000 sets the key for older documents while
  their links are intact and guesses nothing. The key is written by the
  model at the insert (the contracts of the bills or services whose number
  and date are stored), is never taken from a request, never leaves through
  `fields()` / the API, and printing and XML do not read it;
- a new document prefilled from a bill follows the same rule: the form of an
  employee who does not see the contract shows the note instead of the basis
  fields, and the insert takes the basis from the bills itself when the form
  sent none;
- the client of a stored document changes only when it has no bills of the
  former client (step Д1-13): `validateBillsClient()` then checks the stored
  links and the source bills of the rows too (`BILL_CLIENT_ERROR` at the
  client field, nothing named). When the move is allowed, the stored
  contract basis does not survive it: it is cleared (`withBasisSource()`),
  the sources become «none», and the print computes the basis for the new
  client;
- the other package reads `cms_contract_id` through
  `$deal->hasAttribute('cms_contract_id')` and guards the contract class with
  `class_exists()`: with an older `skeeks/cms` there are no contracts and every
  form prints as before;
- a printed form names the contract to the client and to any employee who may
  print the bill — that is the purpose of the form. A card is different: the
  bill and document cards list «Договор» through `BillContracts::visible()`
  (`forManager()` of the employee, never for a guest) with a note when the
  contract is not printed; a hidden contract is not named. The line «Основание
  в счёте» of the bill card and the API (`contract_basis` of a bill) come from
  `BillContracts::cardBasis()`: the text of the contracts the employee sees
  and only a count of the rest; the raw column is never given out:
  `ShopBill::fields()` drops it, so `toArray()` and every API answer that
  serializes a bill as a relation (a service, a payment, a document) cannot
  carry the number of a hidden contract. The leak audit caught exactly this —
  a column that stores numbers or names of related records is removed from
  `fields()` in the same change that adds it.

## Control lists

Lists a person works through; there are no «нет договора» notifications.

- `CmsDealQuery::contractControl()`: `none`, `active_none`, `ended` (an acting
  service whose contract is expired or terminated — the shown state through
  `CmsContractQuery::stateCondition()`), `has`; `acting()` is «switched on and
  not past its end». The filter «Договор» of «Услуги» and its two ready tabs
  («Действующие без договора», «Договор истёк или расторгнут») use it.
- Companies: the option «Есть услуги без договора» of the existing ready filter
  (`custom` = `deals_no_contract`) and the column «Договоры» (`countContracts`,
  acting main contracts) — correlated subqueries that keep `forManager()`
  inside, so a number never counts records the employee does not see. Clients:
  only the filter `deals_no_contract` (personal services, without a company).
- A saved view keeps its own columns and filters, so migration `m261210_130000`
  adds the column after its anchor column and appends the filter in the views
  already saved, and inserts the two tabs once per site (a site that already has
  a public tab with that name keeps it). A view without the anchor column (an
  export view) is not changed. An option added to an existing select filter
  needs no migration.

## API tools (`cms-mcp`)

Verified 2026-12-10 (step Д1-4: `cms-mcp` `services\CmsContractService`,
`CmsDealService`, `tests/contract-tools.php`; the tools and their arguments
are described in `cms-mcp/AGENTS.md`, «CRM contracts»).

- The tools take the screen's path and add no rule of their own: records
  through `forManager()` of the OAuth employee, create and update through a
  validated `save()`, a mark through `ContractActionForm` →
  `ContractService`. So the sign-proof rule answers `SIGN_PROOF_ERROR`
  through the API too — for a second signature and for a contract entered as
  active at once. The test compares lists with the model's selections
  (`forManager()`, `state()`, `signed()`, `contractControl()`,
  `availableContracts()`) instead of repeating their conditions.
- A status-changing action is a dry run without `confirm`: the form is
  validated and the answer says what will happen (the contract becomes active,
  draft children are closed); nothing is written.
- Marks, the snapshot and files are refused by name in create and update
  arguments: a silently ignored `signed_party_at` would look saved.
- Deleting and the dated actions of the daily job (`prolong`, `endRefusal`)
  are not tools.
- Files are read only. A form attaches a file by a `TemporaryUploads` token of
  a web session; a bearer request has no session, so the API has no way to
  attach one. `sent` by mail or on paper therefore passes only for a contract
  that already has a file attached by a person (the only one is taken, of
  several `cms_storage_file_id` names one); through ЭДО with the operator it
  needs none. Its preview says that the CRM sends nothing. A
  second signature passes through the API with a confirmation that is already
  there (a file attached by a person, an ЭДО sending with the operator) or
  with `edo_operator` (and optionally `edo_external_id`) in the signature
  call itself — the
  tool sets `proof` to ЭДО and the sending is recorded with the signature.
- A service serialized anywhere says only «указан» about a contract the
  employee does not see: the serializer of the package removes
  `cms_contract_id` (it does not null it — a record sent back would unlink the
  contract) and sets `contract_hidden`. On writing, an id outside
  `forManager()` is refused before the model with one text for a hidden and a
  missing contract: `CmsDeal::validateContract()` words «не найден», «с другим
  клиентом» and «недоступен» differently, which suits a form whose select
  offers only available contracts and would tell an API caller which ids
  exist. A hidden contract is not accepted as a list filter of services either.
- A related contract (the parent, the replaced one) is named only inside
  `forManager()`; the services of a contract are `getDeals()->forManager()`
  plus the number of hidden ones, as the card.
- A hidden related contract leaves no trace in an answer, in a card and in a
  list alike: `parent_id` / `replaces_contract_id` are removed from the record
  (`parent_hidden`, `replaces_hidden`, `is_child` tell what is there),
  `children_hidden` and `replaced_by_hidden` are numbers, and a hidden
  contract is not accepted as a `parent_id` / `replaces_contract_id` filter.
- A file is given with `download_url` — the protected download of the contract
  card (it needs the session of the employee in the CRM), never the public
  address of the storage. The generic storage tools follow:
  `cms_storage_file_list` has no contract files, `cms_storage_file_get`
  answers «not found» for a file of a hidden contract and gives no address or
  storage path for a visible one.
- A date argument is a real calendar day (`2026-12-10`) or a unix time;
  `2026-02-30` and relative words are refused, not turned into some day.
- No new OAuth scope (`cms.deal.*`, `cms.deal_reference.read`): a new one
  would make every client authorize again.
- An older core: the tools are registered only when the contract classes exist
  and answer «migrations are not applied» without the tables; the deal tools
  ask `CmsDeal::hasContractColumn()` through `method_exists()`.

## Daily job and reminders

`contract\ContractDaily::run($now)` — the agent `cms/contract/daily`
(`cmsAgent.commands` with `jobType` `cms.contract-daily`, the pattern of
`cms/crm/protection`). It is a cms-job schedule: the scheduler pushes the job,
and without the `jobs` component cms-agent refuses a schedule with a job type
(`CmsAgentModel::validateJobConfiguration()`) and never runs its name as a
command ([background-jobs.md](background-jobs.md), «Scheduler bridge»). An
installation without cms-job starts `php yii cms/contract/daily` by its own
cron entry. Every step reads its contracts by batches in the order of the id
(the rows leave their selection while it is walked):

1. `ContractService::endRefusal()` — a refusal whose `ends_at_planned` day has
   passed becomes terminated on that day (draft children are closed);
2. `ContractService::prolong()` — an active main contract with
   `is_auto_prolong` and `prolong_months` whose term is over gets the next term
   from the day after the last one; a missed period is caught up in one feed
   entry (`ContractFeed::TYPE_PROLONGED`, «Продлён»); a refusal, a draft, an
   empty `prolong_months` are not prolonged;
3. reminders (below).

Both service methods re-read the row under `FOR UPDATE` and check the
condition themselves, so two runs never prolong twice and a caller needs no
guard. A contract without auto-prolongation is not changed when its term ends:
«Истёк» is only the shown state.

Notification kinds are core ones (`ContractDaily::notifyKinds()` inside
`Notifications::coreKinds()`, category «Клиенты и предложения», audience
employees): `contract.prolonged`, `contract.expired` (important),
`contract.refusal_deadline` (important; `CmsContractQuery::CONTROL_REFUSAL_SOON`,
the text names the last day to refuse — `ContractDaily::refusalDeadline()`),
`contract.unsigned` (sent and not signed by both sides for 7 days, then once
every 7 days for `UNSIGNED_WINDOW_DAYS` = 84 days (12 weekly reminders) after
the sending — the limit is the owner's decision of 11.12.2026; later the
document only stays in the list «Отправлены, не подписаны». A replaced contract
is not reminded at all. Child documents
are reminded too, the text names what was sent).

The refusal reminder counts days of the last day to refuse (`end_at −
notice_days`): with the term through 31.12, notice 10 and remind 7 that day is
21.12 and the contract is in `refusal_soon` from 14.12 through 21.12.

- The recipient is `ContractDaily::recipient()`: the responsible, otherwise the
  author — an active employee who is in `forManager($user)` of the contract. In
  the console that check needs a session-less `user` component set for the call
  ([backend-notifications.md](backend-notifications.md), «Notifications created
  by background jobs»). Today «своё» is seen without a link to the client, so
  the check passes for both; it guards a change of that rule.
- One event is told once by `eventKey`: `contract.<kind>:<id>:<the date the
  event is about>` — the new `end_at`, the expired `end_at`, the `end_at` of the
  refusal deadline; for `contract.unsigned` also the number of the 7-day step,
  which is what makes the reminder repeat weekly and never twice in a week.
- «Договор истёк» is told only within 30 days after the term
  (`EXPIRED_WINDOW_DAYS`): the first run on a site with old contracts does not
  flood, and a read notification removed by the retention does not come back.
- The row refers to the contract by `model` (no stored URL).
- In SQL a negation of a condition over a nullable column is written out
  (`is_auto_prolong = 0 OR prolong_months IS NULL OR …`): `NOT (a AND b)` is
  NULL for an empty `prolong_months` and silently hides the row.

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
  personal contracts of a person; an own service under a hidden contract).
- Step Д1-2: `contract-deal-link-stand.php` (the rule of the link, what an
  employee may choose, the control selections, deleting), `contract-daily.php`
  (prolongation, the end after a refusal, every reminder once, the weekly
  repeat; the moment of every run is passed explicitly);
  `contract-migrations-repeat-stand.php` also covers `m261210_120000` (every
  interruption point, the rollback refused while services are linked — on rows
  of the test, the stand copy of `cms_deal` first loses the column) and
  `m261210_130000` (views, tabs, a repeat, the rollback).
- Step Д1-10 (m261211_110000 of `skeeks/cms`: `cms_contract.replaced_end_at`,
  `stale_at` of files and sendings; m261211_120000 of `skeeks/cms-shop`:
  `shop_bill.contract_basis`): `contract-states.php` section 1 (the state
  «Заменён» in the function and in SQL), 7h (replacement: signed / not signed,
  the start ahead, an earlier own end, auto-prolongation, the feeds without
  the other contract, an employee who does not see the old one, reopen,
  «Отменить замену», child documents), 7i (a change of a side after reopen:
  old copies and the old ЭДО number do not confirm, a new copy does; no change
  — the confirmation acts; a completion is not a change);
  `contract-daily.php` (replaced contracts are not prolonged, told or
  terminated); `contract-review-stand.php` «Д1-10» (the cards and windows
  through the controller, the bill card and «Обновить основание»);
  `bill-contract-basis.php` (a refusal up to the last day, the record of a
  bill and everything that must not change it, the recalculation, a bill
  without a record, the document of a bill); `cms-mcp`
  `contract-tools.php` (the state, `unreplace`, `stale`). A test that leaves a
  refused action re-reads the contract: the object keeps the mark the rolled
  back transaction did not store.
- Step Д1-11 (the fixes of the release review; m261211_140000 — the unique
  replacer, m261211_150000 — the feed texts): `contract-states.php` 7j (a
  replacement between clients, a role in a request, stale objects, `save(false)`,
  the ЭДО operator on every path, the files a sending may name, a database
  without the columns, the feed of a term change),
  `contract-review-stand.php` «Д1-11» (the ids in forms, a foreign contractor
  in the creation form, the form and the API answer of an УПД),
  `contract-daily.php` (В8, В9), `bill-contract-basis.php` (Б1, Б6),
  `contract-migrations-repeat-stand.php` (the migrations of 11.12: every
  interruption point, the rollback refused with stored marks, the readiness of
  the columns on the real schema between two statements). A check added for a
  fix must fail without the fix: several of these gaps were tests that took
  the wrong behaviour for a success.
- Step Д1-12: `contract-states.php` 7k (the old contract signed after the new
  one: returned to work and signed again, a draft signed second, a terminated
  and a draft replacer, the start of the replacer before and after);
  `cms-mcp` `contract-tools.php` «the journal» (every level: `cms_log_list` by
  type, search and record, `cms_log_get`, `cms_log_stats`, the ids in the data
  of an entry, `cms_company_timeline_get`); `crm-leak-audit.php` (the journal
  calls with the proof under the administrator).
- Step Д1-13: `bill-contract-basis.php` (the sources of a document basis
  after the basis of the bill is refreshed: one and several contracts, the
  source replaced by a visible contract, an unknown source, a manual basis,
  the migration; a change of the client of an УПД, an act and a waybill),
  `contract-review-stand.php` (the forms of a new and a stored document, the
  card, `shop_bill_get` / `shop_document_get`), `crm-leak-audit.php` (the
  own УПД after the recalculation, in a transaction that is rolled back) and
  `contract-file-removal-stand.php` — the only contract test with real
  commits (a rollback, the regular refusal, a commit, a nested transaction,
  a deleted draft); it works on its own records and removes them.
- Step Д1-14: `bill-contract-basis.php` (a contract without a number: the
  source by the id of the bill basis, several contracts, a manual date, the
  states and their migration; the journal of a document and of a bill, the
  stored entries; the search of bills; a guessed number),
  `contract-review-stand.php` (a limited employee through the real
  controller and the API services: the journal of an УПД, an УПД by a
  contract without a number), `contract-deal-link-stand.php` (the journal of
  a service, the migration of the ids), `contract-tools.php`
  (`cms_crm_history_get` by levels), `crm-leak-audit.php` (the journal of the
  own УПД, an УПД by a contract without a number, the history of the client).
  A check of a list proves itself under the administrator.
- Step Д1-15: `contract-states.php` 7l (a sending by mail, on paper and
  through ЭДО and both signatures without the file — refused; «Другое» and a
  copy «до смены сторон» do not count; with the text ЭДО needs no signed
  copy; the file of the window; an appendix; the last file of a sent
  contract; a contract marked before the rule; the selection in SQL),
  `contract-review-stand.php` (the card without a file, the windows of a
  sending through ЭДО and of a signature, the warning), `contract-tools.php`
  (the same text in the API, in the dry run too). The fixture
  `tests/support/contract-stand.php` gives every contract its text
  (`'text_file' => false` — a contract without files): most tests are not
  about the file. Tests that sent and signed through ЭДО without any file
  were rewritten — the owner withdrew that behaviour.
- Step Д1-3: `cms-shop/tests/bill-contract-basis.php` (which contract is a
  basis, rows and bills, the prints, documents and the XML, the stored basis
  after a termination, a core without the column, visibility in cards);
  `crm-leak-audit.php` opens the own bill and document of a service under a
  hidden contract.
- `m261210_120000` (`RepeatableMigrationTrait`) refuses its rollback while a
  service is linked to a contract; `m261210_130000` restores the saved views
  and removes its tabs on rollback. A rollback of ready tabs (`m261210_110000`,
  `m261210_130000`) removes only rows without an author (`created_by` is null
  for the rows of a migration): a public tab a person made under the same name
  stays, on every site.
- Step Д1-5: `contract-review-stand.php` — requests of the real controller
  actions (a POST of the form, the card, the download) as a limited employee:
  the term of a hidden parent, related contracts in the card, marks and the
  author in a POST, the number hint, files (a foreign one, after the access is
  taken away, removal through the storage, a failed replacement of the only
  scan), replacement chains, the snapshot of a contract entered as active, two
  signatures on stale objects, the schedule without cms-job, a department head
  and a neighbour department; `contract-daily.php` — the first and the last
  day of a reminder, zeros, the New Year, the window of «не подписан».
- Step Д1-6: `contract-states.php` 7b — a sending without a file is refused
  by the window and by the service by mail and on paper, through ЭДО it needs
  the operator and the number and no file; with a file of the window, with
  the only file, with several files; the second signature confirmed by ЭДО in
  its window (active, the sending recorded, one error otherwise); the card attachment (role,
  right, feed entry, a terminated contract); `contract-review-stand.php`
  «Д1-6» — the same through requests of the controller (the steps of the card,
  the note of the window, a hidden contract is 404); `contract-tools.php` —
  `sent` without a file through the API. A test that marks a sending gives it
  a file (`$stand->token()`).
- The form of a contract keeps «Файлы» right under the sides and the subject,
  above the term and the reminders; a file is optional at creation.
- The fixture `$stand->contract()` gives the side requisites unless the test
  names `contractor_id` itself (null — a side without chosen requisites):
  most tests mark sendings and signatures. `contract-states.php` 7f and
  `contract-review-stand.php` «Д1-8. реквизиты…» check the rule itself.
- Step Д1-8: `contract-states.php` 7e — ЭДО with the mark (both records, one
  transaction, no file), without it, another method, a contract signed by us,
  the other side signed first (active with the ЭДО document, refused and
  nothing left without it), no right to sign (the service replaced in the
  container for the check); `contract-review-stand.php` «Д1-8» — the window
  and the steps of the card through requests; `contract-tools.php` — the API
  default is off.
- The steps of a draft card name both ways before a sending («Через ЭДО:
  подпишите и отправьте у оператора… печать и скан не нужны. Почтой или на
  бумаге: подпишите, приложите скан…»); after an ЭДО sending signed by us the
  third step is «Дождитесь подписи контрагента в ЭДО и отметьте её». A
  signature window of a contract with an ЭДО sending (`hasEdoSend()`) says
  that no file is needed.
- Step Д1-7: `contract-states.php` 7d — the caption of every role, an upload
  of the form without a role, the checkbox, `other` and a sending, a signed
  copy only from an action, the removal mark and the rule of the last
  confirmation; `contract-review-stand.php` «Д1-7» — the same through
  requests (no role select in the form and the windows, the captions of the
  card, `attach-signed`).
- A check must tell a refusal from a breakage: `crm-leak-audit.php` reports an
  HTTP 5xx, an empty answer or a tool that threw a PHP or database error as
  `FAIL` («не проверено»), never as «no leak»; `refused()` of
  `cms-mcp/tests/contract-tools.php` accepts only what a service says to the
  caller (exactly `yii\base\Exception` or a `UserException`). The audit
  contract is a real basis of a bill, has a file, a child document of the
  employee and a replacement.
- Step Д2-2а (m261213_160000: `signer_gender` of a contractor and of both
  sides of the snapshot, `cms_contract_send.recalled_at`):
  `contractor-signer.php` 4a (the field, the card, DaData fills nothing, the
  form and the API), `contract-snapshot.php` (the gender is fixed, a snapshot
  written before reads «не указан»), `contract-states.php` «Д2-2а» (the
  recall: who may, what stays in the history, the feed text, ЭДО, a
  signature of either side, a replacement, a child, no column),
  `contract-daily.php` (no reminder after a recall), `contract-tools.php`
  (`reopen` through the API, `recalled`), `contract-migrations-repeat-stand.php`
  (every interruption point; the readiness on each intermediate schema).
- Step Д2-3 (m261214_100000): `contract-numbering-stand.php` — the format
  and its errors, the counter by the kind, our requisites and the year, a
  rollback and a removal, a manual number and the counter that catches up, a
  taken number passed over, child documents, «Присвоить номер», the work
  without the migration, the forms and the short form through the real
  controller, and **two processes creating contracts of one kind at the same
  moment** (the same file started twice by `proc_open`, every creation in a
  transaction held open for a while: the numbers are all different and go one
  after another). A check of a counter that calls it twice in one process
  proves nothing about the lock — use the two processes.
  `contract-migrations-repeat-stand.php` covers the migration.
