# Templates of contracts and the generated file («Шаблоны договоров»)

Verified 2026-12-13 on the skeeks.com Windows stand (`skeeks/cms`, step Д2-2:
templates with editions, marks, the provider of the data of a kind, the DOCX
generated from a template, «чего не хватает»; step Д2-2а: the word by the
gender of the signer, the optional library, the generation after a recalled
sending; an administrator and an ordinary employee). The contract itself — states, marks, files, visibility —
is [crm-contracts.md](crm-contracts.md); the plan and the owner's decisions
are in the platform plan (`crm/contracts-technical-d2.md`). Here — only what
the code does.

The numbers of contracts and the short form «Новый договор» (Д2-3) are in
[crm-contracts.md](crm-contracts.md), «Numbers». Not built yet, so not
described: PDF (Д2-4), the letter «на подпись» (Д2-5), the API tools (Д2-6).

## What is stored

Migration `m261213_120000` (one for the step; the code works without it —
`CmsContractTemplate::ready()` is true only with every table and column, and
then nothing of the templates is offered or asked).

- `CmsContractTemplate` (`cms_contract_template`): the site, the kind of
  contracts, the name, `child_kind` (empty — the main contract; otherwise an
  appendix or an agreement), `our_contractor_id` (optional: only for these
  our requisites — our requisites in a template are marks, so one template
  serves every our legal entity), `is_active`.
- `CmsContractTemplateVersion` (`cms_contract_template_version`) — an
  edition: `number` inside the template, `storage_file_id` (the DOCX),
  `comment`, `is_current`, `tags` (JSON: the marks found at the upload). An
  edition is never changed (`beforeSave()` throws) — a correction is a new
  edition; only `makeCurrent()` moves the mark. Exactly one current edition.
- `cms_contract_type.default_template_id` and `data_provider` (the code of
  the provider of the kind, below).
- `cms_contract`: `template_version_id`, `template_data` (JSON `values`,
  `rows`, `left`), `generated_at`, `generation_status`
  (`none` / `queued` / `done` / `error`), `generation_error` —
  `CmsContract::generationAttributes()`.
- `cms_contract_file.template_version_id` — «сформирован по редакции»
  (`CmsContractFile::$isGenerated`).
- Foreign keys: an edition used by a contract or by a file of a contract and
  the file of an edition are `RESTRICT`; the default template of a kind is
  `SET NULL`. A template contracts were generated from is switched off, not
  deleted (`isUsed()`).

## The marks

Syntax `${name}`; a name is latin lower-case letters, digits, `_` and `.`
(`ContractTags::NAME_PATTERN`).

- `contract\template\ContractTags` is the one class of the marks:
  `catalog()` (groups with descriptions — the memo of the templates section),
  `names()`, `values($contract, $user)`. Add a common mark there and nowhere
  else.
- The values of a side come from `CmsContract::getOurRequisites()` /
  `getPartyRequisites()` — the snapshot when the contract has one, otherwise
  the live contractor. The snapshot does not keep the bank, the mailing
  address and our ЭДО operator: these are read from the contractor.
- The postcode and the mailing address are joined only by
  `CmsContractor::postalLine()`: DaData writes the whole address (the
  postcode first) into `mailing_address` and the postcode into
  `mailing_postcode` too, so a plain concatenation prints the postcode twice.
- An empty value is an empty string. Nothing is declined: the genitive of a
  signer is what the manager typed, and with an empty genitive the phrase of
  the preamble has no «в лице» (the nominative is never put there).
- Composite marks: `<side>.intro` — «<полное название>, ОГРН …, ИНН …, в лице
  <должность> <ФИО>, действующего на основании <основание>»; a sole
  proprietor has no «в лице» unless a representative is named (a position or
  a basis is filled); `<side>.requisites` — lines without the empty ones.
- `<side>.acting` — the word «действующего» or «действующей» by the gender
  of the signer (`CmsContractor::signerActingWord()`; not told —
  «действующего»), for a phrase a template builds itself. `<side>.intro`
  uses the same word.
- `parent.*` of a child document is read through
  `ContractTags::parentOf($contract, $user)`: an employee who does not see the
  main contract gets empty values, and the generation is refused for him
  (`ContractGenerator::PARENT_HIDDEN_ERROR`) when the template uses them.

## The additional fields of a kind

Step Д2-3а (owner's decision 14.12.2026; m261214_150000): a kind of contract
names its own fields, a manager fills them in the contract, a template takes
them by `${field.<code>}`. They are the **standard related properties** of the
platform — as the elements of a form of the form builder — not a mechanism of
the contracts: `CmsContractTypeProperty extends RelatedPropertyModel` (owned
by a kind), `CmsContractProperty extends RelatedElementPropertyModel` (the
values, `element_id` is the contract), the standard behaviour
`HasRelatedProperties` on `CmsContract` and the standard handlers
(`PropertyType*`) draw the inputs and give the text of a value. A new set of
«свои поля» of another CRM record is built the same way, not with a table of
its own.

What the contracts add, in `contract\ContractTypePropertiesTrait`:

- The properties of a contract are the active ones of its kind **and of its
  document** (`child_kind`: empty — the main contract, else a child kind, as a
  template) — `getRelatedProperties()`,
  `CmsContractTypeProperty::documentQuery()` / `forDocument()` /
  `forTemplate()`. A child document takes the kind of its parent, so the
  document is what tells the fields of an appendix from those of the contract.
- The values are a part of the contract: `load()` takes them from the same
  request (`RelatedPropertiesModel[code]`), the validation of the contract
  asks them (`validateTypeProperties`), `saveTypeProperties()` saves them in
  `afterSave()` — inside the transaction of the save and before its events,
  so the journal entry of the contract names the changed fields
  (`CmsLogBehavior::$log_extra_changes`; the behaviour writes an entry also
  when only the extra changes exist). `setTypePropertyValues()` gives values
  from code, `getTypePropertyTexts()` reads them as texts.
- `required_mode` (`warn`, `block`) **instead of** the standard `is_required`:
  the standard flag refuses to save a record without the value, and a draft
  is saved incomplete (the short form creates it with the sides only). The
  model keeps `is_required` at 0. An empty field is a line of
  `ContractGenerator::missing()`: `block` stops the generation only when the
  chosen template has the mark of the field, otherwise — and for `warn`
  always — it is a warning. The line carries `anchor` (the id of the input,
  `#relatedpropertiesmodel-<code>`): «Исправить» opens the form of the
  contract at the field.
- The form elements offered are `CmsContractTypeProperty::handlers()` — those
  whose value is a text of a template (text: a line or several lines; a
  number). A list, a file or an element needs its own text rule and, for a
  list, the table of its values: add the handler there together with them.
- The code is the name of a mark: required, lower-case latin letters, digits
  and `_`, unique in the kind (not in the site). Nothing invents it.
- The values belong to the property, not to its code: a change of the code
  keeps them (the old mark in an uploaded template becomes «нечем
  заполнить»); a change of the kind of a draft never moves a value to a field
  of the same code of another kind (the values of the former kind stay and
  come back with it). A property with values is not deleted
  (`HAS_VALUES_ERROR`, the foreign key is RESTRICT) and not moved to another
  kind or document — it is switched off (`is_active`): the forms, the memo
  and the marks do not show it, the values stay.
- The marks: `ContractTags::catalog($provider, $properties)` /
  `names($provider, $properties)` get the fields of the document of a
  template (the group `FIELDS_GROUP` of the memo), `values()` adds
  `field.<code>` of the contract — so the generation, `template_data` and
  `isOutdated()` take the fields as every other mark. A multi-line value
  keeps its line breaks in the document.
- After a contract is fixed the fields follow «Предмет»: they are edited by
  the rule of the contract itself (`ContractService::ACTION_UPDATE`), nothing
  is added and nothing is loosened.
- Administration: `AdminCmsContractTypePropertyController` (the standard form
  of a property with the settings of its handler) as the tab «Дополнительные
  поля» of a kind (`BackendGridModelRelatedAction`); the section is the
  administrator's, a field is written by who has
  `CmsContractTemplate::PERMISSION`. A select of the form does not show an
  option with an empty value as chosen, so «Не обязательно» and «Основной
  договор» have their own values (`REQUIRED_NONE`, `DOCUMENT_MAIN`) stored as
  empty.
- The values are data of the contract: no column of `cms_contract`, no list,
  no search; the card and the form show them to who opens the contract. The
  API tools of a contract are not changed (reading and writing the fields
  through the API is step Д2-6); `template_data`, which the tool gave before,
  holds the values a file was made with.
- A value the standard model treats as empty (`''`, `0`, `'0'`) is not
  stored: a field cannot hold a bare zero.

## The provider of the data of a kind

The extension point for marks of a project or a package:
`Skeeks::$contractDataProviders` (code => class or Yii config of a
`contract\template\ContractDataProviderInterface`), read through
`ContractDataProviders`; a kind of contracts chooses one
(`cms_contract_type.data_provider`). The core registers none.

- `name()`, `tags()` (for the memo and the check of an upload), `values()`,
  `rows()` (table name => rows; the marks of a row are named
  `<table>.<column>`), `missing()` (`text`, `blocking`, `url`).
- Every method gets the acting employee: a provider reads its records by
  their own visibility rule and never puts into the text what he does not
  see. In a background job the employee of the request comes in the payload.
- A code of a provider that is no longer registered gives no provider; the
  stored value may stay.

## The check of an uploaded file

`DocxTemplate::inspect($path, $known)` needs only `zip` and `dom`:

- `tags` — found in the body, the headers and the footers, in the order of
  the text; `unknown` — nobody fills them (a warning: the mark stays in the
  text as it is); `outside` — in footnotes and comments, where nothing is
  replaced (a warning);
- `broken` — the edition is not accepted: a mark torn by the formatting of
  Word (its parts lie in different runs of a paragraph — found by comparing
  the text of the paragraph with the borders of its runs), a mark not closed
  in its paragraph, a wrongly written name. Each has the name of the mark and
  what to do. The library could glue a torn mark by dropping the markup
  between its parts; the upload refuses instead, so the person sees which
  mark to retype;
- `error` — not a readable DOCX (`NOT_DOCX_ERROR`).

`CmsContractTemplateVersion::upload()` checks, stores the file, numbers the
edition under a lock of the template row and keeps the found marks.

## The document

`DocxTemplate::render()` uses `phpoffice/phpword` (`TemplateProcessor`)
through `DocxProcessor`, loaded only after `DocxTemplate::available()`:

- one pass over the marks (`fill()`): the library replaces mark after mark, so
  a value that itself holds `${…}` would be replaced by a later mark; here a
  value is never read again;
- a value is escaped as XML, a line break is a break of Word; a mark without
  a value stays in the text and is returned as `left`;
- a table row holding the marks of a provider's table is repeated
  (`cloneRow`) or, without rows, removed;
- a part that was not in the template is not written (the library writes an
  empty settings part into a document made not by Word);
- every written part is checked to be well-formed XML before the file is
  saved.

The library is optional — `suggest` of `skeeks/cms`, not `require` (owner's
decision 13.12.2026; it needs the extensions `zip` and `gd`). Without it:

- templates and editions are uploaded and checked as before; the list and
  the card of the templates section show `DocxTemplate::NO_LIBRARY_NOTICE`
  (the generation is off, what to install);
- the card of a contract offers neither the button nor the step «Сформируйте
  файл договора» — `ContractGenerator::isOffered()` (`available()` and
  `can()`) is what a card asks, never `can()` alone;
- a direct request still answers `NO_LIBRARY_ERROR` («чего не хватает», the
  window, the generator).

`DocxTemplate::zipAvailable()` is asked before `ZipArchive` is named: without
the extension `inspect()` answers `NO_ZIP_ERROR` and the upload is refused
with that text.

## The generation

`contract\template\ContractGenerator` (through the container):

- `denyReason()` — the right of editing the contract, and the contract is not
  fixed (`isFixed()`): a draft with no snapshot of the requisites and no
  signatures. The snapshot is the sign of Д1 «sent or signed»; «Вернуть в
  работу» clears it, the summary `sent_at` stays after a return and is not
  asked. After a sending the file and `template_data` do not change. A sent
  contract nobody signed is returned to work with its sending recalled
  ([crm-contracts.md](crm-contracts.md), «A recalled sending»): the snapshot
  is cleared, so the generation is open again.
- `missing($contract, $version, $user)` — «чего не хватает», each line with
  `blocking` and a target the controller turns into a link. Blocking: no
  library, no template or edition file, the requisites of both sides (the
  rule of Д1-8), a field of a side the template really uses (ИНН and address
  of an organisation or a sole proprietor; the signer fields of an
  organisation by the marks that need them — `intro` needs both genitives
  and the basis), the number when the template has `${contract.number}`, the
  hidden main contract, a blocking remark of the provider. Warnings: no
  e-mail for documents, no signer the template does not use, marks nobody
  fills, the gender of the signer of an organisation not told while the
  template uses `intro` or `acting`, and an empty date of the contract while
  the template uses it — a warning by the owner's decision of 13.12.2026,
  not a block: a contract may be prepared before its date is known. A sole
  proprietor needs no signer.
- `generate()` — one transaction under the lock of the contract row: the
  values, the document, the stored file, a `CmsContractFile` with the role
  `draft` and `template_version_id`, the earlier generated files removed
  (links now, the storage files after the commit —
  `ContractFileRemoval::schedule()`), the state, a feed entry
  (`contract_file`, without the number of the contract). A file a person
  attached is never touched. A generated file a sending names is kept as the
  sent file (`role = sent`, the mark cleared). A failure rolls everything
  back and removes the bytes already stored.
- The state columns are written by `updateAttributes()`: no journal entry, no
  model events. They are not safe attributes, not grid columns and not
  journalled (`safeAttributes()`, `gridAutoColumnsExcluded()`,
  `no_log_fields`).
- `request()` — in the request without the background jobs
  (`jobsAvailable()`), otherwise the asked-for state (`queued`, the edition)
  and a job `cms.contract-generate` (`overlapPolicy = coalesce`, the key is
  the contract; the job reads the edition from the contract when it runs —
  `runQueued()`). A refusal a person can correct is the state `error`, not a
  failure of the job; an error of the library is `error` with a general text
  and the job fails. A queued generation not picked up for
  `QUEUE_STALE_SECONDS` is made in the request by the next ask.
- `isOutdated()` — a common mark would get another value now: the card says
  «сформируйте заново».
- The generated file is the text of the contract, so the rule «без файла
  договор не отправляется и не подписывается» is met at once and every file
  rule of [crm-contracts.md](crm-contracts.md) applies to it.

## The PDF of a generated file

Step Д2-4 (m261214_170000). After a DOCX is generated the CRM makes a PDF of
it by LibreOffice without an interface and keeps it beside the DOCX as a file
of the contract of the same kind («текст договора»).

- **The converter is a setting of the site**: `Skeeks::$contractPdfConverter`
  (the path to `soffice`) and `$contractPdfTimeout`. Empty — the site has no
  converter: nothing starts a process, a contract is issued in DOCX, the card
  says so in one quiet line (`PdfConverter::NOT_CONFIGURED`). Code never
  assumes the program exists; a test names its converter itself
  (`tests/support/contract-stand.php` switches the setting of a stand off).
- `contract\template\PdfConverter::convert()` is the only place that runs the
  program, and any other external program of a package is run the same way:
  no shell (an array of arguments to `proc_open()`); a working directory of
  its own per run with the profile of the program
  (`-env:UserInstallation`), a copy of the document under a neutral name and
  the output — removed in `finally`; an environment of its own (`HOME`,
  `TMPDIR` are that directory: the user of the web server needs no home); a
  time limit, after which the process **and everything it started** is killed
  (found by the working directory in their command line); the result is
  checked (exists, not empty, begins with `%PDF-`). The profile is written
  before the start with the macros off and the links of a document never
  updated, the document is opened by the Word filter only: a DOCX made from a
  template an employee uploaded is still an untrusted file.
- A refusal is a `PdfConverterException` with a reason in words
  (`NOT_STARTED`, `TIMEOUT`, `FAILED`, `EMPTY_RESULT`); the technical text goes
  to the application log, never to a person.
- **The pair is a link, not a guess**: `cms_contract_file.source_storage_file_id`
  of the PDF names the DOCX it was made from, in the same contract
  (`ContractPdf::docxOf()` / `pdfOf()` / `state()`). The PDF goes with its
  DOCX: a regeneration replaces both, a removal of the DOCX in the form
  removes its PDF (`CmsContractFile` after delete →
  `ContractPdf::removeMadeFrom()`); a PDF a sending names stays as the sent
  file, no longer a pair. After a sending or a signature the pair is as fixed
  as the DOCX.
- `ContractGenerator::generate()` converts right after the DOCX transaction,
  in the same job or request; the state stays `queued` («Файл формируется…»)
  until the conversion ends. A refusal of the conversion never cancels the
  contract or the DOCX: the reason is kept in `cms_contract.pdf_error` (a
  service column, as the state of a generation) and the card offers
  «Сформировать PDF» — `ContractPdf::request()`, the action `pdf` (POST, the
  right of editing the contract): the conversion alone, the DOCX is not
  generated again. A new generation clears the reason of the former file.
- Only a generated DOCX is converted; a text a person attached is not.
- The preview of the card is the browser's own viewer in an `iframe` by the
  address of the action `file` with `inline=1`. That action shows inline
  **only** a PDF the CRM itself made from the generated file and only when its
  bytes begin as a PDF (with `nosniff`, a `Content-Security-Policy` that runs
  nothing and `frame-ancestors 'self'`); every other file, a PDF a person
  uploaded included, is a download whatever the request asks.
- A generated DOCX and its PDF are one text of the contract:
  `CmsContract::defaultSentFileId()` offers the PDF as what is sent.

## Rights and places

- The permission «Шаблоны договоров» (`CmsContractTemplate::PERMISSION`, an
  administrator by default; `rbac/init` after the update): the section
  `AdminCmsContractTemplateController`, editions, the default template of a
  kind (`CmsContractType::validateDefaultTemplate()` asks the same).
- Generation — whoever may edit the contract; the window is the hidden action
  `generate` over `ContractGenerateForm`, the state for the card —
  `generation-state`.
- «Исправить» of a line of «чего не хватает» (step Д2-2б) opens the standard
  action window over the window of the generation, at the input to correct,
  and the list is asked again after a save there — the pattern is
  [backend-ui-assets.md](backend-ui-assets.md), «A link „Исправить“ from one
  action window to the form of another record». A line of `missing()` names
  its `target`, the `id` of the record and the `field` to correct (the id of
  a template for lines about its file and marks — its card is opened; without
  one — the list of the section). Where it leads and who may open it is one
  method of the controller, `generateFixTarget()`: the contract — whoever has
  the window; the requisites of a client — `cms/admin-company` and
  `CrmAccess::canEditContractor()`; our requisites — an administrator; the
  templates — `CmsContractTemplate::canManage()`. A remark of a provider with
  its own `url` is opened as given: the provider answers for the access.
- The file of an edition: `admin-cms-contract/template-file?version=` — an
  employee of the contracts section on the site of an active template of an
  active kind, or who manages templates. The generic download, the common
  list and the removal through the storage follow
  `CmsContractTemplateVersion::storageFileDenied()` /
  `storageListCondition()` / `onStorageFileDelete()`; the first two are asked
  inside `CmsContractFile::storageFileDenied()` / `storageListCondition()`,
  so the storage section gets both rules by one question.
- A caller that asks the rule of contract files only for a file linked to a
  contract does not get the rule of the editions that way: the API tools
  `cms_storage_file_get` / `cms_storage_file_list` of `cms-mcp` gave the
  public address of an edition file until they asked
  `CmsContractTemplateVersion` themselves (found by the leak audit). Any new
  reader of storage files asks both models.

## Tests

`contract-template-tags.php` (the phrases, the values, the check of a file,
the document, the work without the library), `contract-generation-stand.php`
(own records with real commits: templates, «чего не хватает», the generation
in the request and by the job, rights and the real controller),
`contract-migrations-repeat-stand.php` (every interruption point, the
readiness on each intermediate schema), `crm-leak-audit.php` (the generation
of a foreign contract, the templates section without the permission, the
files). The documents of the tests are made by code
(`tests/support/docx-fixture.php`); a list page of a section is checked by an
HTTP request — `runAction()` of a test has no backend for a grid. A check
of «without the library» or «without `zip`» names a missing class in
`DocxTemplate::$libraryClass` / `$zipClass` and restores it in `finally`.
