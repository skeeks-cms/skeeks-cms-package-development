# Package blocks in CRM cards and versioned client documents

Verified 2026-10-23 with `skeeks/cms-proposal` (the "КП" block) on the
skeeks.com Windows stand: lead, company and deal cards, light, dark and a
375 px viewport.

## Card blocks (`CrmCardBlocksWidget`)

A package that owns CRM data of its own (proposals, later bills, messenger
chats) shows it in the lead, company and deal cards through the core place
`skeeks\cms\widgets\admin\CrmCardBlocksWidget` (`skeeks/cms` 6.4.9.64). Core
renders only what handlers return and knows nothing of the packages; do not
add a package block to a core view.

- Subscribe in the package bootstrap (web applications only), guarded by
  `class_exists()` so the package still works with an older core:
  `Event::on(CrmCardBlocksWidget::class, CrmCardBlocksWidget::EVENT_BLOCKS, fn(CrmCardBlocksEvent $e) => ...)`.
- The event carries `owner` (the card record: `CmsLead`, `CmsCompany`,
  `CmsDeal`), `position` (`POSITION_ASIDE` in lead and company cards,
  `POSITION_MAIN` under the deal card, which has no aside), `blocks`
  (id => trusted HTML) and `priority` (id => order, lower first, 100 by
  default; equal priorities keep the order handlers added them). Empty HTML
  is dropped.
- The client card (`/cms/admin-user/view`, after "Реквизиты") is a place
  too, with a `CmsUser` owner. Employees open the same view: a handler for
  clients checks `!$owner->is_worker` and renders nothing for employees;
  record source values refuse employees as well (`proposal-client:user.ID`).
  Verified 2026-10-23 with `cms-proposal` (client card 1672).
- A service card outside CRM uses the same place: the hosting site card
  (`cms-hosting` `admin-vps-site/view`, under the properties, before DNS)
  renders `POSITION_MAIN` with a `HostingVpsSite` owner. Its blocks follow
  the card's own `sx-properties` rows rather than the contact-block look.
  The skeeks.com project adds "Товарная база" there from its bootstrap.
  Verified 2026-11-25 on the Windows stand (site 1413).
- A block looks like the neighbouring contact blocks (owner decision
  2026-10-23): a `BackendSurfaceWidget` (`titleTag h2`, `raised`,
  `responsive`) with the `CrmContactBlockWidget` markup and classes —
  `sx-contact-list`, rows `sx-contact-row` (icon, `sx-contact-label`,
  `sx-contact-value`, `sx-contact-note`, status in `sx-contact-actions`; the
  hover plate comes with them), `sx-contact-empty` for "… пока нет" and the
  full-width `sx-contact-add` "+ Создать …" under the list, not a button in
  the header. Register `CrmContactsAsset`; no package CSS. The handler checks its
  own permissions and the visibility of every record it lists (its
  `forManager()` scope); it renders nothing for a guest or an employee
  without administration access.
- "Создать …" in a block opens the standard create window of the package
  controller with a record source (`?source=`, see
  [record-sources.md](record-sources.md)) through
  `sx.classes.backend.widgets.Action`; the default `updateSuccess` reloads
  the card after saving. Do not add `_sxb[noa]` to such URLs.
- One block for all four CRM cards at once (`cms-ai` `CardBlock`, 2026-12-22): take the record by its kind instead of the class and ignore
  `position`. Buttons that open a panel of the page instead of a backend window are delegated `data-*` attributes on the same
  `sx-contact-add` links. The company card needs `cms/admin-company/manage`, not only `cms/admin-company`: a test employee needs both.
- Test: `skeeks/cms/tests/crm-extension-points.php` (order, priority,
  position, empty blocks, the three views render the place).

## Phone and email rows, and the client's contacts in a deal card

Verified 2026-10-28 (П2г-1) on the skeeks.com stand: deals 670 (company),
481 (a person), 64 (no client); an administrator and an employee with
«Свои сделки и данные компании».

- A phone or email row of a company, a client or a deal is built by
  `CrmContactBlockWidget::phoneItems($phones, $controllerId, $owner, $options)`
  / `emailItems()`: the "⋮" menu of the row controller (`editable`), SMS
  and «Позвонить» (`call` adds attributes such as `data-lead-id`), «Письмо»
  (`mailto`, replaced by the mail package) and package actions through
  `contactActions()`. Company, client and deal cards use the same rows; do
  not rebuild them in a view.
- `limit` + `moreUrl` of the block show the first N rows and «ещё N» to the
  card that has them all.
- Contacts live in the company or the person (
  [platform-plan `crm/links-contract.md`](https://github.com/skeeks-cms/platform-plan/blob/main/crm/links-contract.md), п. 12). The deal card (`views/admin-cms-lead/_client.php`)
  shows the people (first 3), the phones and the emails (first 5) of the
  company, else of the person, with the deal as the `$owner` (the context of
  calls and letters). «Добавить телефон/email» opens the create window of the
  company or client phone/email controller, so the model checks repeats
  (`CrmDuplicateGuard`); «Добавить человека» is the company card's partial
  `views/admin-cms-company/_add-person.php`. The buttons need
  `CrmAccess::canEditClientData()`; a new phone or email of «Свои сделки» —
  `canAddClientContact(..., $leadId)` with `?lead_id=`
  ([crm-access-levels.md](crm-access-levels.md)).
- Requisites and links of a deal with a company or a person are those of the
  client (`views/admin-cms-lead/view.php`): the company's `contractors` and
  `links` (a person — `cmsContractors`, no links), their «⋮» and «Добавить …»
  go to the company or client controllers by `canEditClientRecord()` (from
  `edit`; «Свои сделки» reads them). The deal has no «Добавить реквизиты /
  ссылку» of its own then.
- The deal's own phones, emails, addresses, requisites and links are «…из
  обращения»: shown only while the deal has neither a company nor a person;
  sorting moves them to the company created or found. A service, a bill and a
  document are tied to the deal by `cms_lead_id` (a payment — through its
  bill), but their payer is the client's requisites, never the deal's own.
  Old deals of a client may still keep own requisites
  (`cms_lead2contractor`) or links (`cms_lead_link`) — moving them to the
  client is П2г-2.

## Record source type of a package

`Skeeks::$recordSources` keeps one provider per source type. A package whose
source only creates its own records must not register a generic key such as
`lead` or `deal`: core or another package will need it for its own target
("сделка из лида"). Prefix the type with the package and put the kind into
the id: `proposal-client:lead.15`, `proposal-client:company.3`,
`proposal-client:deal.7` (`ProposalClientSource`, `supports()` only its own
model). `enforce()` sets the client again before validation, so the form may
hide the client fields when it is opened from a card.

## A client document whose sent version never changes

A document the client receives by a personal link (a proposal; the same
shape suits other sent documents) keeps its content in versions:

- The document row holds the client, the responsible employee, the status,
  the validity and `current_version_id`; texts, lines, totals and a copy of
  our requisites (as `ShopBill::fillContractorSnapshot()`) live in the
  version, lines in their own table with `sort`.
- A version gets `sent_at` at its first sending. From then on the model
  refuses any change except the attributes the sending itself stores (the
  PDF file id) in `beforeSave()`, and refuses `delete()`; line models check
  the version's `sent_at` in `beforeSave()`/`beforeDelete()`. A rule, not a
  form check: services, API tools and bots meet the same refusal.
- One service writes content for every caller: saving into an unsent
  current version edits it in place; saving while the current version is
  sent creates version N+1 and makes it current; "Новая версия" copies the
  current version on purpose. Feed entries are written by the service for a
  new version, never by the editing window.
- The first version is made in the document's `afterSave($insert)` with
  `transactions()` returning `OP_INSERT`, so a document never exists without
  content whichever way it was created (window, record source, API).
- The content editor is a hidden-model `BackendModelUpdateAction` tab with
  a form model only (`on initFormModels`, `isSaveFormModels = false`, the
  service in `on beforeSave`), see "Single-record domain operation forms" in
  [backend-model-controller.md](backend-model-controller.md). A tab of a
  card uses `'buttons' => ['apply']`: `save` is "save and close" and leaves
  the page.

Test: `skeeks/cms-proposal/tests/proposal.php` (SQLite memory: numbering per
site, first version from a template, editing in place, the locked sent
version, a new version on editing, feed entries of the client and its
company).

## Sending a ready document from the block

When a team sends the same few ready documents to many clients (shared
presentations of `cms-proposal`, verified 2026-10-23), give the block a
second full-width action next to "+ Создать …" that opens a small picker
window with the client's record source value (`?source=proposal-client:lead.29`):
the ready documents, the most sent first, a client-side search once the
list is longer than about seven, and per row what this client already got
("Отправляли …", "Открывал …"; sending again stays allowed). A row is a
plain link to `MailUi::sendUrl('<type>:<id>', $record)` inside the same
window, so "Отправить клиенту" opens with this client's contacts: two
clicks from the card. Without documents the picker links to creating one.

## The block of actions over the feed (`CrmCardActionsWidget`)

Lead (deal), company and client cards have one block of actions over the
feed, as "Дело / Комментарий / Задача / Ещё" of Bitrix24:
`skeeks\cms\widgets\admin\CrmCardActionsWidget` (`skeeks/cms`, verified
2026-10-28 on the skeeks.com stand: deals 880, 795, 670, companies 2910,
2787, 2903, 3112, client 1722, an administrator and a manager, light, dark,
375 px). A row of action tabs, under it
"Примечание": a one-line field that opens into `CmsCommentWidget` with
"Отправить", "Отмена" (`isShowCancel`, `data-sx-comment-cancel`) and
"Закрепить". Pinned entries are shown once, right under the block, with the
feed's pinned marking and no surface title (`getLogs()->activity()->pinned()`);
the feed below skips them (`CmsLogQuery::notPinned()`), so unpinning moves
an entry back into the feed. Do not add separate
button rows or a separate comment surface to a card.

- A card connects it with one call inside the pjax container of its feed (a
  sent note reloads the container and the block folds back):
  `CrmCardActionsWidget::widget(['model' => $model, 'commentUrl' => [...add-comment route...], 'actions' => $cardActions])`.
  `commentUrl => null` drops the note tab (no rights to write).
- The card's own tabs come first, in the order given (`actions`: id =>
  `label`, `icon` of `BackendIcon`, and either `url` of a backend window
  opened by `sx.classes.backend.widgets.Action` with extra `window` options,
  or `options` of a button — `onclick`, `data-*`, a delegated class such as
  `sx-telephony-btn`; or `items` — a choice under the tab, id => `label`
  with `url` or `options`, one item makes a plain tab; `more => true` puts a
  tab into "Ещё", where a choice is listed as "Позвонить: Рабочий, +7 …").
  The deal card gives "Задача", "Позвонить", "Письмо", "Не дозвонились";
  company and client give "Задача" (`CmsTask[cms_company_id]` /
  `CmsTask[cms_user_id]` preselect the record; nothing for an employee) and
  `CrmCardActionsWidget::contactTabs($owner, $phones, $emails)`: "Позвонить"
  with the call button of the phone rows (`sx-telephony-btn`, `data-value`)
  and "Письмо" with the onclick a package gives the email row
  (`EVENT_CONTACT_ACTIONS` `mailto`: with `cms-communication` always its
  "Написать" window; an employee without a mailbox that may send — own or
  shared, `CmsCommAccountAccess::send_level` — gets the window with the
  reason and, for an administrator, a link to the mailboxes; no `mailto:`),
  `mailto:` only on a site without the mail package; several phones or
  emails make a choice. The block holds only contact and
  record actions: adding people or client data stays with the contact blocks
  and their access level ([crm-access-levels.md](crm-access-levels.md)).
- What the client card offers (`client()`): "Задача" and "Сделка" (the
  create form with the client chosen), "Позвонить", "Письмо", the package
  tabs, and in "Ещё" the records of the card tabs — "Услуга", "Счёт",
  "Платёж" (заплатили нам / мы заплатили), "Документ" (types of
  `ShopDocument::optionsForType()`, the reconciliation act through
  `create-reconciliation`). Each opens the existing create form of its
  section; none is shown unless the employee has the right of that card tab
  (`cms/admin-company/manage`, `cms/admin-user/manage`) and the `create`
  action of its controller is allowed (`isAllow`, `canCreate()`). Do not add
  a new create form for the block — add the tab of the existing one.
- The records of a deal (`leadRecordTabs($lead)`, in "Ещё"): "Услуга",
  "Счёт", "Документ" open with `<Form>[cms_lead_id]` only — the form takes
  the client of the deal (`LeadLinkField::applyLeadClient()`), the server
  checks it (`CrmAccess::validateLeadLink()`); "Платёж" is of the client
  (`ofClient`: a payment is tied to a deal through its bill), once, without
  a choice of deal. Each needs `CrmAccess::leadLinkReady()` of its table and
  `canCreate()`; none for a deal without a client or one the server refuses
  (`canActOnClient($user, $client, $leadId)`). The reconciliation act is of
  the company, not of a deal: only for who acts on the company itself. The
  deal card adds them when the employee works with the deal; "Свои сделки"
  and "edit" get them in the client card through `dealTabs()`, by their
  open deals, and none without one.
- Tabs use the text colour; the muted colour reads as disabled.
- The header of a company, a person client and a deal shows
  `CrmCardActionsWidget::headerTools($record, $icons, $controller)`: the
  icons «Позвонить» and «Письмо» are the very actions of the block (same
  phone choice, CRM letter window, choice of an own deal; no action — no
  icon), then «⋯» with every action of the block and «Ещё» (rows first),
  «Примечание» opening the note of the block (`#sx-crm-note` on another
  tab), and «Удалить» last under a separator, red, from
  `BackendModelHeader::deleteActionData($controller)` (the same delete action
  and its rights; the confirmation names the record and counts its deals,
  services, bills, payments, documents). The header then gets
  `actions => false` (no trash icon). One source: `cardConfig()`
  (`clientConfig()`, `leadConfig()`) feeds the block and the header — never
  build card actions in a view. An unsorted deal shows only «⋯» beside
  «Взять в работу» / «Не продажа»; a narrow screen hides the icons (they are
  in «⋯»). No SMS or `tel:`/`mailto:` icons outside the block actions.
  The actions of the deal itself — «Редактировать» (the `edit` action is not
  a tab: `isVisible => false`, its URL works), «Клиент сделки», «Сменить
  ответственного» — are actions of `leadConfig()` marked `record`: in «Ещё»
  of the block and first in «⋯» over a line, one list for both menus («Удалить»
  only in «⋯»), with their windows and rights; the company and the client
  keep their «Редактировать» tab. A deal without a client shows one inactive
  item «Услуга, счёт, платёж, документ — сначала укажите клиента сделки».
  An open menu is moved inside the screen by the block script.
  Every button of the header side (`.btn`, `.sx-button` incl. `--sm`, menu
  summaries) is the medium button height by cms-backend `ui.css`
  (`.sx-model-header__toolbar`), the status beside them is centred: a card
  never sizes its header buttons itself.
- A mouse click leaves no focus frame (`:focus:not(:focus-visible)` in
  cms-backend `ui.css`: no outline, no Bootstrap focus shadow of `.btn` and
  `.sx-button`, a primary button keeps its own shadow); keyboard focus styles
  go on `:focus-visible`.
- A person client card has the same list tabs as a company: Услуги,
  Документы, Звонки (the standard sections with `cms_user_id`, their own
  `forManager()` scopes), and its bills are the CRM bills.
- The tabs of the three CRM cards keep one order, set only by the `priority`
  of their backend actions from `crm\CrmCardTabs::PRIORITY_*` (no per-card
  numbers; a tab hidden from an employee does not shift the others):
  Профиль / Карточка сделки, Сделки, Услуги, Счета, Платежи, Документы, the
  own finance tabs of a person (Чеки, Бонусы, Заказы), Задачи, Звонки,
  История этапов, Доступ, Редактировать, Активность.
- Every list tab of a card has the button «Новая …» over its grid (and in its
  empty state) — `CrmCardTabs::createOver()` in the `on gridInit` of a related
  tab, `CrmCardTabs::attach()` over a list a card renders itself. The button
  is the action of the card block of the same key
  (`CrmCardActionsWidget::recordActions()`: lead, task, service, bill,
  payment, document, bonus), so the tab and the block never differ in the
  form, the preset client or deal, the rights and the choice of an own deal
  on «Свои сделки»/"edit"; several links make a menu (deals, document types,
  «Заплатили нам / Мы заплатили»). No button where the section has no
  `create` (calls come from telephony, checks from the cash register). The
  bills of a person are the CRM bills (`/cms/admin-cms-bill`, `cms_user_id`);
  `/shop/admin-bill` is the read-only list of order bills.
- One comment composer for every card: the note of `CrmCardActionsWidget`
  (one line «Напишите …», a click opens CmsCommentWidget with «Отправить» /
  «Отмена»), never a bare always-open editor in a card. A card pinning a
  "result" names it by `pinLabel` («Результат по задаче»); its pinned entries
  are rendered once under the block (`getLogs()->activity()->pinned()`) and
  the feed below is `activity()->notPinned()`, both inside the feed pjax.
- The task card uses `CrmCardActionsWidget::taskConfig($task, $canUpdate)`:
  no call or letter (they belong to the card of the client or deal), only
  «Связанная задача», «Привязать задачу» (the dialog
  `#sx-task-link-modal`: an `AjaxSelectModel` of `forManager()` tasks with a
  scope «По сделке / По компании / Все задачи» sent as `scope`) and «Перенести
  срок» (the edit window, when `update` is allowed). Related tasks are shown
  compactly and only when there are; empty properties are not rendered.
- Company and client cards connect it with one line,
  `CrmCardActionsWidget::client($model, $phones, $emails)`. An employee who
  works with the client only through his deals ("Свои сделки" and "Свои
  сделки и данные компании" — `CrmAccess::canActOnClient($user, $record)` is
  false, `ownDeals()`) sees the same block and tabs (owner's decision
  29.10.2026: nothing is hidden), but every action belongs to his open deal
  (`CrmAccess::ownOpenLeads()`: one rule with the feed and the server
  refusals `CrmAccess::OWN_LEAD_REQUIRED`) and the deal is chosen at the moment of the
  action: one deal acts at once with the line "Действия — по сделке №…";
  several make each tab a choice "Выберите сделку" (`items` with
  `choiceTitle`); none make each tab offer "Создать сделку" (`choice => true`
  keeps a choice of one; the create window has the client preset and opens
  the deal card after the save). The note goes to the feed of the chosen
  deal (`noteDeals`: a select over the editor). The actions of a deal are
  those of the deal card: "Задача" with `cms_lead_id`, calls with
  `data-lead-id`, letters with the deal as context, package tabs with the
  deal as the owner — exactly what `canActOnClient($user, $record, $leadId)`
  accepts (POST `lead_id` of `/cms/telephony/call`, the deal as the letter
  and proposal context). Server checks stay in `CrmAccess` and the models,
  not in the block.
- A package adds its tab through the class-level
  `CrmCardBlocksWidget::EVENT_ACTIONS` (`CrmCardBlocksEvent::$actions`:
  id => `label`, `url` of a backend window, optional `icon`, optional
  `more => true`; `$priority` orders them, entries without a label or URL
  are dropped; `CrmCardBlocksWidget::actions($record)`). `$event->owner` is
  the card record (`CmsLead`, `CmsCompany`, `CmsUser` — check `is_worker`);
  the handler checks its own permissions and returns nothing otherwise
  (`packageActions => false` hides package tabs, e.g. for a read-only deal).
  A package checks `defined(CrmCardBlocksWidget::class.'::EVENT_ACTIONS')` so
  it still works with an older core. References: `cms-proposal`
  ("Отправить презентацию", "Отправить КП"), `cms-communication`
  ("Добавить в список рассылки").
- The row stays one line at any width: every row tab has a hidden copy in
  "Ещё", and `crm-card-actions.js` (`CrmCardActionsAsset`) moves the tabs
  that do not fit into the menu on load, resize and `pjax:end`; `rowLimit`
  (6) caps the row before measuring. "Ещё" is a native `<details>` closed by
  an outside click, a chosen item or Escape, with the semantic menu tokens.
  Tabs only open their action: the server side of each action does not
  change when it moves between the row and the menu.

## A create window that goes on to the next step

The ajax form of `BackendModelCreateAction` (ActiveFormAjaxBackend) closes
its window a second after saving, whatever button was pressed; in the pjax
path `submit-btn=save` closes it too. A window that should go on (a new КП
to its items, then to "Отправить клиенту") sets the next URL in the create
action's `on afterSave` (`$action->afterSaveUrl`, returned in the ajax
response) and replaces the form's `activeFormConfig.clientCallback`: on
success it triggers `model-create`/`model-update` on the opener with
`submitBtn: 'apply'` (the card still refreshes when the window closes) and
sets `window.location` to `data.afterSaveUrl`. An extra "Сохранить и …"
button in an update form sets `submit-btn` to its own value and submits the
form; the update action keeps that value in `data.submitBtn`. Reference:
`cms-proposal` `ProposalUi::nextStepFormCallback()` (verified 2026-10-23).

## A tab of a package in a core section

A package adds a tab to a core section (the leads section: "Канбан",
"Таблица", "Отчёт", then "Импорт" of `cms-communication`, verified
2026-10-23) without a core change: `BackendController::$actionsMap` is
merged into `actions()`, and controllers are created through the DI
container, so the package bootstrap (web only) extends the controller's
container definition, keeping whatever is there:

```php
$class = \skeeks\cms\controllers\AdminCmsLeadController::class;
$definition = \Yii::$container->getDefinitions()[$class] ?? [];
$definition['actionsMap']['comm-import'] = [
    'class' => \skeeks\cms\backend\ViewBackendAction::class,
    'name' => 'Импорт', 'icon' => 'fas fa-file-import', 'priority' => 28,
    'callback' => [\vendor\package\controllers\AdminImportController::class, 'renderLeadsTab'],
];
\Yii::$container->set($class, $definition);
```

Show the package's records in such a tab with its own standard grid, not a
hand-made table: create the package controller, give its `index` action the
tab's `configKey`/`backendShowingKey` through `actionsMap` (grid settings
are kept per tab), set the action's `url` to the tab's `urlData` and return
`$index->run()` — the way core shows another controller's list in a tab
(`AdminCmsCompanyController::documents()`; with a parent record
`BackendGridModelRelatedAction` does the same). Reference:
`cms-communication` `AdminCmsCommImportController::renderLeadsTab()`.

The tab inherits the section's permission (`cms/admin-lead`); the package
grid filters anything narrower. Rows, "create" and every next step open in
the standard backend window (`sx.classes.backend.widgets.Action` with
`isOpenNewWindow`; links built with `enableEmptyLayout()` only, never
`_sxb[noa]`); forms inside the window post and redirect with
`BackendUrlHelper::...->setBackendParamsByCurrentRequest()` so the next step
stays in the window; the window page triggers
`sx.Window.openerWidgetTriggerEvent('model-update', {submitBtn: 'apply'})`
and the list reloads when the window closes. Hide the package controller's
own `index`/`create` tabs (`isVisible => false`) so the window has no tab
bar. A tab list **with filters** gets the tab's `url` in the `actionsMap` config
too, not after the action is created: `BackendGridModelAction::init()` builds the
address of the filter form from it, and a later `$index->url` sends the filters to
the package controller — out of the card, over all its records (verified
2026-12-22, `cms-ai-service` `AdminAiUnitEntryController::renderTab()`, one list as
a tab of its section and of a service card). Prefer this to a separate menu item when the feature belongs to the
section.

## Windows of a package on a core record (hidden actions of its section)

A package that acts on a core record from its card (the unit account of a CRM
service, `cms-ai-service` step У2-4, verified 2026-12-21 on the skeeks.com
stand: service 6652, an administrator and an employee without the service)
adds its windows as hidden actions of the core section, the same way as a tab
(`actionsMap` through the container definition): `BackendModelUpdateAction`
with `isVisible => false`, `size => small`, `buttons => ['save']`, a form model
in `on initFormModels` and `isSaveFormModels = false`; the block opens them with
`sx.classes.backend.widgets.Action` (`isOpenNewWindow`, the URL with
`enableEmptyLayout()->enableNoActions()->enableNoModelActions()`) and the card
reloads after the save. The section's own record scope applies for free
(`ManagerScopedModel`: a record the employee does not see is 404).

- **`accessCallback` replaces the section's permission check**
  (`BackendMenuItem::getIsAllow()` calls only the callback): repeat the
  section's permission in it (`cms/admin-company` for services, with the
  administration access and the record's `forManager()`), never only the
  package condition. The callback receives the action
  (`$action->controller->model`).
- **The ajax path of `BackendModelUpdateAction` does not catch exceptions of
  `on beforeSave`**: a business refusal thrown there is a failed request, not
  a message. Do the operation in the form model's `afterValidate()` when the
  form validates for a submit (a flag set in the action's `on beforeValidate`,
  which runs only for a submit) and turn `UserException` into an error of a
  field: the window shows it under the field and stays open.
- A repeated submit of the same window: issue the idempotency key when the
  form opens (`Html::activeHiddenInput` in an `HtmlBlock` — `HiddenField`
  renders a label) and pass it to the operation. When the operation creates a
  service, a unique key alone is not enough for submits at the same moment: saving
  a `CmsDeal` recounts the protection of the client (`CrmProtection`), two
  transactions meet on the client's row and one ends as a deadlock (500 instead of
  «created»). Take a named lock of the key around the transaction (`GET_LOCK`),
  look for the finished operation under it, keep the unique key as the last guard
  (verified 2026-12-22 with six simultaneous requests, `UnitServiceForm`).
- Server-side number filters (spaces in «10 000 000») need
  `'enableClientValidation' => false` on the number rules: the browser checks
  the raw value before the filter.
- A live summary of the form (what will happen, in words) is an extra hidden
  `BackendModelAction` of the same section returning JSON
  (`Response::FORMAT_JSON`), counted by the same code as the save; the date
  field (`DateTimeInputWidget`) writes its hidden input without an event, so
  the page compares the values now and then.
- A column of the package in the section list: `actionsMap['index']['grid']`
  with `columns` and `visibleColumns`. The core controller merges its own
  actions after `parent::actions()` (which carries `actionsMap`), so a listed
  `visibleColumns` comes first; list the section's leading columns before
  yours (`['checkbox', 'actions', 'customName', 'aiUnits']`) — the grid keys
  columns by code, a repeated code keeps its first place. A column most records
  have nothing to say in is given only in `columns`, without `visibleColumns`: it is
  off by default and offered in the settings of the list. Never put
  `rowOptions` or `on init` there: they replace the section's own. Prefetch
  the page's records once in the column value
  (`$column->grid->dataProvider->getModels()`).

## A bulk action of a package in a core section

A package adds a bulk action to a core section ("В список рассылки" of
"Компании", "Лиды", "Клиенты", `cms-communication`, verified 2026-10-24) the
same way as a tab: an `actionsMap` entry in the container definition of the
core controller with `BackendModelMultiWindowAction` (see "Bulk actions and
iframe mass editing" in [backend-model-controller.md](backend-model-controller.md)).
The marked rows and "для всех" (every row of the section's current filters,
collected by the grid) come for free; give the action
`modelsQueryCallback` with the section's own scope (`forManager()`,
`cmsSite()`), a `permissionName` of the package and a small form model of
the package (`formModel` may be a config array with the section name).

- A section whose default columns have no `checkbox` gets it through the
  same definition: `actionsMap['index']['grid']['visibleColumns'] = ['checkbox']`
  is merged before the controller's own list, so it comes first. Saved user
  column settings still win.
- A static callback of the form for the action fields must not be called
  `fields()`: it collides with `yii\base\Model::fields()` and the class fails
  to load (a 500 in the window; `php -l` does not see it).
- The built-in browser of the desktop app answers "no" to the native
  `confirm()` that "для всех" and `data-confirm` use; test those with
  `window.confirm` replaced.

## Counting a section's filter outside its page

A package that saves what an employee filtered in a core section (rules of
mailing lists, `cms-communication` `ListRules`, verified 2026-10-24: the
companies filter "category + Нет оплат" gave 1720 on the page, in a web
request and in a console job) counts it with the section's own code instead
of a filter builder of its own:

- create the section controller (`Yii::createObject($class, [$id, $module])`,
  also in a console application) and take `actions()['index']`;
- run its `grid['on init']` with an event whose sender has the
  `dataProvider` (a component with that property) — this is the section
  scope (`forManager()`, `cmsSite()`);
- build `DynamicConfigModel` from `filters['filtersModel']`, set the saved
  values, keep only explicit fields with `on apply`, create the fields with
  `skeeks\yii2\form\Builder` and trigger `apply` with a `QueryFiltersEvent`
  on each — what `QueryFiltersWidget::run()` does without rendering;
- filters with `HAVING` (`addSelect` of a count) keep their select: add the
  id column under an alias instead of replacing the select.

Read the values from the section page address: `f<widget id>[...]`
(`findex`) over the saved view `sx-bs` (`BackendShowing::config_jsoned`,
`FiltersWidget` → `filterValues`). Automatic column filters
(`StringFilterField`, `NumberFilterField`) have no `on apply` in the action
config: a field the section configures over a column without a class (lead
status, stage, source with `defaultMode`) gets the class the page would give
the column and applies itself (`FilterField`, value `{mode, value: [[...], end]}`);
columns the section does not configure are refused as saved rules.

Store the raw page values, never their meaning, so the section's current
code counts them. Before every count check that each key is still a field of
the section and each chosen option is still among its `items`: a section
silently ignores an unknown key or option, and the saved filter would widen.
Stop such a rule with the reason instead.

`forManager()` without an argument reads `Yii::$app->user`. Count on behalf
of the employee who saved the filter by setting a fresh
`yii\web\User` component (`enableSession = false`, `setIdentity()`) for the
duration and restoring the previous one — a fresh component has no access
cache of another employee, and a console application gets a user only for
that call.
