---
name: skeeks-cms-package-development
description: "Build SkeekS CMS administration sections and customer cabinets using existing backend, scheduler, queue and notification contracts; develop the shared Composer packages that provide them. Use for source-code integration and reusable package engineering, not routine website content or CRM data operations."
---

# SkeekS CMS package development

## Maintain this skill

The canonical source of this skill is the separate repository
`https://github.com/skeeks-cms/skeeks-cms-package-development`. On the SkeekS
Windows workstation its editable working copy is
`C:\SkeekS\dev\php\vendor\skeeks\skeeks-cms-package-development`.

When the user asks to extend or correct this skill, edit that repository.
Do not edit an installed or cached copy under the Codex user directory.

Maintain the skill as part of substantial shared-package work, even when the
user did not separately ask for documentation. When implementation or
verification establishes an important architectural decision, invariant,
reusable backend/admin/cabinet pattern, package ownership boundary,
compatibility rule or development convention useful across sections and sites,
record that durable knowledge in this repository in the same task. Keep
`SKILL.md` concise and route detailed topics to a focused file under
`references/`. Do not record plans, guesses,
one-off project behavior or facts that the source code has not verified, and do
not duplicate the same contract across references.

Choose the documentation owner by what the rule teaches:

- This skill owns reusable CMS contracts: building sections and cabinets,
  standard actions/forms/grids, scheduling, queued work, notifications and
  integration boundaries that consumers should not reinvent.
- A domain package's `AGENTS.md` and linked documents own its business rules,
  specific handlers, lanes, schemas, infrastructure and rollout procedures.
  Being installed under shared vendor does not make those rules universal.
- Project instructions own deployment instances, servers, credentials sources,
  branding and project-only workflows.

For `skeeks/cms-hosting`, read its own `AGENTS.md` and the documents it routes
to. DNS, VPS, service billing rules and per-site worker provisioning belong
there. When domain work reveals a reusable mechanism, document only the verified
common contract here and keep the domain implementation with its package.

## Establish scope

Treat changes as shared framework work. They may affect every project that
installs the package.

Choose the owning package before editing:

- `skeeks/cms`: CMS models, domain behavior and administration;
- `skeeks/cms-mobile`: optional native-app integration and push delivery;
  login sessions and the base devices profile remain in `skeeks/cms`;
- `skeeks/cms-backend`: reusable backend and cabinet controllers, actions,
  widgets, filters and presentation assets;
- `skeeks/cms-backend-admin`: administration-specific component wiring,
  theme subclass, header/footer/quick-access slots, guest/auth layouts,
  administration auth composition and admin-only integrations;
- `skeeks/cms-theme-unify-v2`: temporary compatibility package for old Unify
  layouts, assets and markup while they are being migrated; do not add new
  reusable UI, shell behavior or semantic renderers here;
- `skeeks/cms-mcp`: MCP/REST transports, tool contracts and API services;
- `skeeks/cms-oauth2-server`: OAuth resources, clients, codes and tokens.

Keep OAuth client transport opt-ins in the canonical `cms-mcp/scripts`
clients; do not fork authorization flows in projects. The package's `AGENTS.md`
owns client flags and endpoint validation rules; project memory owns the
approved deployment origin and its transport choice.

## Building a section or cabinet

Start with the existing provider for each part of the feature:

- CRUD, collections, filters and confirmed model actions: `cms-backend`,
  following [backend-model-controller.md](references/backend-model-controller.md).
- Cabinet shell and navigation: the shared backend foundation, following
  [customer-cabinets.md](references/customer-cabinets.md); compose page content
  with [surfaces.md](references/surfaces.md).
- Scheduled triggers: `cms-agent`; background execution, progress, run history,
  cancellation and retries: `cms-job`. Follow
  [background-jobs.md](references/background-jobs.md) instead of adding a local
  queue, worker loop or second schedule table.
  For registering a channel/type/handler and operating the site dispatcher,
  first read the active `skeeks/cms-job/README.md` and `DEPLOYMENT.md`
  ([published guide](https://github.com/skeeks-cms/cms-job/blob/master/README.md)).
  For temporary inputs and intermediate files, also read the active
  `skeeks/cms-job/WORKSPACES.md` and use the managed `JobContext` workspace.
  Its lifecycle contract is summarized in `references/background-jobs.md`.
- Persistent in-cabinet notifications: `CmsWebNotify`, following
  [backend-notifications.md](references/backend-notifications.md). Transient
  UI feedback uses the standard `sx.notify.*` API in
  [backend-ui-assets.md](references/backend-ui-assets.md).

Keep entity permissions and business decisions in the consuming package or
project. Extend a shared primitive only when an existing contract cannot serve
the verified need; read provider code before creating a parallel mechanism.

## Shared backend foundation

The architectural target is one reusable `BackendComponent` foundation for
administration, UPA/client accounts and future role- or product-specific
cabinets. It owns the common shell and page-building rules. Administration
and the current UPA are consumers of this foundation, not separate UI
frameworks. A new site should receive a strong client account out of the box,
then customize it in the project through navigation, permissions, branding,
semantic theme values and exceptional product behavior rather than by forking
the shared shell or controller lifecycle.

Keep `BackendController` as the common controller foundation for cabinet
pages. Keep light/dark mode, the mode switcher and palette customizer on the
shared backend contract so Admin, UPA and future cabinets do not create
parallel implementations.

Customer cabinets consume `BackendAppAsset` and the standard backend shell
directly. `BackendTheme` supplies the comfortable cabinet sidebar by default;
the administration theme explicitly selects the dense default sidebar. Do not
restore `BackendCabinetAsset`, a global `cabinet.css` or a second cabinet shell.
Tune cabinet presentation through the shared `--sx-shell-*` variables and
semantic header/sidebar/footer slots; keep only brand values and exceptional
product screens in project assets.

Keep project-specific text, access rules and visual identity in the project.
Move behavior into a shared package only when at least two controllers,
projects or cabinet types can use the same contract.

For a reusable backend UI primitive, also require the boundary test documented
in `references/backend-ui-assets.md`: prove repeated semantics and states,
keep domain decisions in their owning package, and avoid widening the global
asset graph when an existing backend bundle already reaches every consumer.

## Work conservatively

1. Read the target package's `AGENTS.md` completely.
2. Inspect its Git status and preserve unrelated changes.
3. Use `ast-index` from the shared vendor root before raw search for PHP
   symbols, inheritance, usages and callers.
4. Inspect existing implementations and consumers before changing a public
   property, event, callback signature or default.
5. Keep existing administration backward-compatible. Prefer explicit opt-in
   for new presentation or behavior.
6. Put reusable PHP, markup, JS and structural CSS in the owning package.
7. Expose theme differences through semantic CSS variables instead of copying
   component CSS into every project.
8. New and migrated cabinet HTML uses only semantic `sx-*` classes and
   `data-sx-*` behavior hooks. Remove project-era `portal-*` and Unify
   `u-*`/`u-side-*`/`g-*` classes after moving their required presentation to
   the semantic contract.
9. Do not make Bootstrap classes part of new shared markup or a reusable
   backend contract. Prefer semantic `sx-*` hooks with CSS Grid or flex for
   new and deliberately migrated layouts. Existing local Bootstrap markup may
   remain until its screen is intentionally migrated.
10. Treat Bootstrap independence and complete Bootstrap removal as separate
    milestones. Prioritize migrating Admin pages from `sx-block`/`sx-panel` to
    `sx-surface`; remove Bootstrap layout utilities opportunistically from each
    touched screen, but keep explicit Yii/plugin behavior providers and
    compatibility adapters while they still have consumers. Do not make a
    zero-Bootstrap runtime a prerequisite for the surface migration. Schedule
    complete removal only after separate CSS and JavaScript usage audits prove
    that forms, dropdowns, modals and installed widgets have replacements.
11. Project theme CSS assigns shared `--sx-*` brand values directly; do not
   create a parallel project token graph that only aliases back to `--sx-*`.
12. Domain screens that are explicitly project-owned, such as the current
    `skeeks.com` GPD/store workflow, keep their established layout and
    project CSS. A namespace cleanup to `sx-gpd-*`/`sx-store-*` does not make
    that markup a reusable backend contract; promote only independently
    proven common primitives and do not redesign those screens incidentally.
13. Do not routinely clear published assets when keyed asset URLs already
    provide cache busting.

Do not update the shared vendor index unless the user explicitly asks.

## Use package references

Read the relevant reference completely before acting:

- For revocable browser/mobile sessions, remember-me and native push ownership,
  read [references/user-sessions-push.md](references/user-sessions-push.md).
- For «Войти как пользователь» (an administrator works as another user without
  changing the password: one-time links, the marked short session, the bar,
  denied routes and protected writes, the journal), read
  [references/user-impersonation.md](references/user-impersonation.md).
- For model activity logs, readable relation snapshots, behavior ordering and
  transaction rollback, read [references/model-activity-log.md](references/model-activity-log.md).
- For how an entry of a CRM activity feed looks (the shared frame, the
  content a package renderer gives through `CmsLogEntry`, event icons and
  tones, pinning and actions on touch screens), read
  [references/activity-feed.md](references/activity-feed.md).
- For package migration registration, cms/migrate compatibility, migration
  history identity and the utf8mb4 character set of tables (options of
  `createTable`, converting old utf8 tables column by column), read
  [references/package-migrations.md](references/package-migrations.md).
- For a package that stays off until the project gives its params (params
  group versus `Yii::$app->params`, 404/403 entry points, job types and
  lanes only when configured, tool and per-item rights from config), read
  [references/package-feature-switch.md](references/package-feature-switch.md).
- For third-party `require` constraints, Composer advisory blocking and
  verifying a dependency change against a project lock, read
  [references/package-dependencies.md](references/package-dependencies.md).
- For `BackendModelStandartController`, `BackendGridModelAction`, collection
  renderers, page actions, empty states, adaptive filters, bulk editing through
  standard iframe actions and theme tokens, read
  [references/backend-model-controller.md](references/backend-model-controller.md).
- For personal accounts and customer cabinets built on the SkeekS backend
  foundation, read both
  [references/backend-model-controller.md](references/backend-model-controller.md)
  and [references/customer-cabinets.md](references/customer-cabinets.md).
- For backend/UPA CSS and JS ownership, AssetBundle dependencies, payload
  budgets, icon providers, the shared inner scrollbar and migration away from
  mandatory Unify assets, read
  [references/backend-ui-assets.md](references/backend-ui-assets.md).
- For any rich-text (HTML) field use the shared `RichTextInputWidget` with a
  preset and the same preset on the server (`RichTextBehavior`); read
  [references/rich-text-editor.md](references/rich-text-editor.md).
  `skeeks/yii2-ckeditor` is removed: see the "Rich-text editors" section
  of [references/backend-ui-assets.md](references/backend-ui-assets.md).
- For any date or date-and-time field use the shared `DateTimeInputWidget`
  (kartik date widgets are being removed): options, saved values, markup,
  events and migrating a DateControl field — read
  [references/date-time-input.md](references/date-time-input.md).
- For files attached to a record in a form (comments, letters, tasks): the
  shared compact `AttachmentsInputWidget` ("Прикрепить", drop, paste, chips,
  temporary area until save), read
  [references/form-attachments.md](references/form-attachments.md).
- For new Admin/UPA containers, surface composition and migration away from
  `sx-block`/`sx-panel`, read
  [references/surfaces.md](references/surfaces.md).
- For standard in-cabinet web notifications, the header notification center,
  kinds of events (`notifications->notify()`, groups, bursts), personal
  settings "что и куда", channels outside the CRM and their delivery,
  task notification rules and recipient selection, read
  [references/backend-notifications.md](references/backend-notifications.md).
- For live telephony widgets, employee call isolation, polling, status and
  cancellation authorization, read
  [references/telephony.md](references/telephony.md).
- For the shared shop partner program, its package boundary, financial
  invariants, site scope and project integration, read
  [references/partner-program.md](references/partner-program.md).
- For reusable HTML/PDF reports, print settings, pagination, task-result
  formatting, attachments and default-template migrations, read
  [references/pdf-report-rendering.md](references/pdf-report-rendering.md).
- For free-text search in grids and AJAX selects, query `search()` contracts,
  multi-word queries, phone normalization, join cost and search over large
  bodies or whole threads (a narrow normalized search table), read
  [references/entity-search.md](references/entity-search.md).
- For shared lead ingestion, source adapters, idempotency, source payloads,
  source-submission links and a package naming the origin of a request (its
  client or open deal, `crm\LeadOriginEvent`), read
  [references/lead-ingestion.md](references/lead-ingestion.md).
- For the one duplicate check of companies, people and deals (`CrmMatcher`,
  hidden matches as "уже есть, ответственный …"), employee rights in the CRM
  (`CrmAccess`), sorting «Неразобранное», the deal form "найти или создать",
  assigning a deal without its company and access requests, read
  [references/crm-duplicates-and-triage.md](references/crm-duplicates-and-triage.md);
  for the main responsible, the levels `deal`/`edit`/`full`, «Работать с этим
  клиентом» and «Доступ только по согласованию» —
  [references/crm-access-levels.md](references/crm-access-levels.md).
- For deal pipelines (воронки) and their stages, the implicit pipeline of a
  site without them, the history of stage transitions, moving a deal between
  pipelines, the success criterion that only suggests closing, the kanban of a
  pipeline and the funnel report by the history, read
  [references/crm-pipelines.md](references/crm-pipelines.md).
- For «Откуда узнали» (the advertising source of a deal, `CmsLeadReferral`)
  versus the channel `source_type`, its automatic filling by marks, the first
  page of a visit and the called number, the channel «Визит» and its form,
  the report and the API, read
  [references/crm-lead-referrals.md](references/crm-lead-referrals.md).
- For protection of public forms of the form constructor (suspicious
  submissions saved instead of dropped, the signed one-time stamp, pluggable
  bot checks, the server-confirmed conversion event, limits, phone checks,
  diagnostics instead of request dumps), read
  [references/public-form-protection.md](references/public-form-protection.md).
- For login codes by SMS, call and email (limits by recipient, IP and site, the
  invisible browser check added to the login widgets, attempts and lifetime
  of a code), read
  [references/login-code-protection.md](references/login-code-protection.md).
- For creating a task, lead, deal or other CRM record from a source (a
  letter, a call) in the standard create window (`?source=<type>:<id>`,
  `Skeeks::$recordSources`), read
  [references/record-sources.md](references/record-sources.md).
- For a package's own block in lead, company and deal cards ("КП", later
  "Счета": `CrmCardBlocksWidget`, `EVENT_BLOCKS`), a package tab in a core
  section (`actionsMap` through the DI container), a bulk action of a
  package there or a section filter counted outside its page, hidden windows of
  a package on a core record (`accessCallback` replaces the section's check,
  operations in the form's `afterValidate`), quick sending of ready
  shared documents from that block, and for client documents that keep
  every sent version unchanged (proposal versions), read
  [references/crm-card-blocks.md](references/crm-card-blocks.md).
- For sending a package's document (proposal, bill) to a client by mail, SMS
  or later messengers with a personal link per send ("Отправить клиенту",
  "Прикрепить из…", `communication.sendables`, `SendableInterface`), read
  [references/client-sends.md](references/client-sends.md).
- For the public page of such a document by the code of one sending (no
  sign-in, no site counters, honest "opened" by a page signal, link checks
  of mail services, a transition page with UTM marks, "Принять",
  "Задать вопрос"), for the shared signal script, and for marks and the
  personal code in links of letters with visits of our sites counted in
  the feed (also from a site on another installation), read
  [references/client-link-pages.md](references/client-link-pages.md).
- For advertising consent and opt-out of a contact by topics, the stop list,
  the check before an advertising send, the opt-out page with RFC 8058 one
  click and List-Unsubscribe, and imports of recipients into leads with
  duplicates, read
  [references/mailing-consent.md](references/mailing-consent.md).
- For mailing campaigns (an audience fixed at launch, a letter per recipient
  through the ordinary mail service, an offer document per recipient from a
  template, pluggable campaign channels, the pace of a manager's mailbox in
  a long-waiting job, the report, lists of recipients and the rules of every
  mailing: frequency per contact, "не мешать менеджеру", one letter per
  company), for mailing services (a send-only driver behind an ordinary
  mailbox, delivery events by webhook, the stop list), for personal links
  made in jobs and for the audience of the new CRM model (a base imported into
  a list as companies and contacts without deals, warm signals), read
  [references/mailing-campaigns.md](references/mailing-campaigns.md).
- For messenger bots (Telegram, MAX): the driver boundary, a bot as an
  account of its channel (`findMailboxes()` for mail code), durable receipt
  by webhook or poll and ordered applying, sending through the CRM only, a
  stand with production bots, read
  [references/messenger-bots.md](references/messenger-bots.md).
- For MCP/REST read tools of a package for AI clients (the client history
  as the card feed, the client overview, `params['cmsMcp']` extensions
  instead of a `cmsMcp` config block, masked contacts and hidden personal
  links), read [references/ai-read-api.md](references/ai-read-api.md).
- For MCP/REST action tools for AI clients (AI prepares, a person sends or
  launches; `confirm=true` with a dry run; per-row refusals; the server-set
  "Подготовлено ИИ" mark from the OAuth client; limits and journal; sending a
  checked own draft with a separate scope, a check fingerprint and an
  idempotency key, honest send states; an explicit letter purpose, files by
  storage id, a server list for test sends), read
  [references/ai-actions.md](references/ai-actions.md).
- For the SkeekS AI engine step contract (token usage, usage limits per
  employee and per site — runs and tokens without the cache, checked only
  before a new order — model and effort, runs and events), read
  [references/ai-engine.md](references/ai-engine.md).
- For SkeekS AI units (1 million = 1 USD at the API price, counted once in `ChatApi::finish`, special cases, pictures
  counted by the executor and stored by the service, never added twice) and the
  unit account of a service (an append-only journal, the row lock and the order of locks, idempotency keys,
  below zero, renewal, burn; runs tied to the account: the switch, the debit in `finish`, the acceptance check under
  the account lock with READ COMMITTED; the CRM side: service type, resource, rights of the service, the term through
  the model, days in the CRM time zone, the scheduled burn and warnings; the section «SkeekS AI» with its list and
  journal), read [references/ai-units.md](references/ai-units.md).
- For the launch environment of SkeekS AI engine commands (one entry with
  replaceable implementations, limits, network mediator, key gateway, what an
  unprivileged systemd service can and cannot do), read
  [references/ai-launch-environment.md](references/ai-launch-environment.md).
- For SkeekS AI engines that work in a folder (the engine's own program in the
  chat's draft, adapters of programs, the session pointer, usage as session
  totals, honest failures and usage of a broken launch, stop paths, the executor's MCP server and what its tools may decide,
  sign-in by a gateway or a subscription), read
  [references/ai-folder-engines.md](references/ai-folder-engines.md).
- For pictures of SkeekS AI engines (one shared `image_generate` tool of the
  executor for every engine, the provider behind a thin layer, one generation
  at a time in an empty folder through the launch environment, the result
  checked by its bytes, refusals without workarounds), read
  [references/ai-images.md](references/ai-images.md).
- For storage of SkeekS AI working folders (who owns place and who owns
  references, two-pass store cleanup by the CRM's live keys, quotas and 507
  refusals, crash-safe archive of drafts, the daily reconciliation job,
  restic backups), read [references/ai-storage.md](references/ai-storage.md).
- For installing the SkeekS AI executor on a machine (a repeatable script with
  `--check` that never writes settings or keys, the service user's systemd
  manager and its bus, a clean environment for commands run as the service,
  permissions of secret files, the browser with its sandbox and an honest
  trial launch), read
  [references/ai-installation.md](references/ai-installation.md).
- For one SkeekS AI executor serving several central services at once (the
  main CRM and a stand with a copy of its database: a request told by its
  bridge key, a run as service and number, folders per service, shared engines
  and a per-service share of runs), read
  [references/ai-executor-services.md](references/ai-executor-services.md).
- For several executors of one SkeekS AI service (where a client's service lives,
  a key per server, a silent server that holds nobody, a queue per server,
  pictures drawn by the machine that has the subscription, the shared gateway of
  models with passes of runs and its ledger), read
  [references/ai-servers.md](references/ai-servers.md).
- For the life cycle of SkeekS AI working folders (deleted chats and the project
  trash with a term, nothing removed for good by a request, journal-first moves
  settled after a crash, chats «without files», deleted or disabled sites,
  moving stored bytes out of the database), read
  [references/ai-lifecycle.md](references/ai-lifecycle.md).
- For SkeekS AI projects (a project with a number of its own, hidden projects of chats without one, one class of rights for
  every entry point, lists of chats and projects and pages of the window, a chat moved to another project by the executor first and the records after, the project's name and
  description as data in the prompt, links to records of the CRM and a kind added by another package, who pays), read [references/ai-projects.md](references/ai-projects.md).
- For the keys and targets of a SkeekS AI run (the link key of the bridge, the CRM, a site the assistant manages, a kind of target added by
  another package, issuing and withdrawing its key, confirmed writes on a site, the check of a site by a program), read [references/ai-targets.md](references/ai-targets.md).
- For a package that adds its own operations, blocks, sign-in application or a special work paid by somebody else to SkeekS AI (`Extension`, `RunWork`), and for moving a
  part of a package into another one, read [references/ai-extensions.md](references/ai-extensions.md).
- For SkeekS AI used by clients (whose a project, a chat and a run are, profiles of a person, «all contacts of the company» on top of
  `dealAccess`, a run that never has the CRM, the only payer, sites opened to a service, a gift once for a person and a phone, places kept
  for the studio, an employee looking at a client's conversation), read [references/ai-clients.md](references/ai-clients.md).
- For a talk of a guest with the assistant before the sign-in (a call to a model without an engine, contacts as marks, the brief from a talk, limits and money of guests,
  the consent), read [references/ai-guest-talk.md](references/ai-guest-talk.md).
- For changes the assistant makes without a button («Подтверждать за меня»: the mode of a
  chat, a run without the CRM, the kind's list of what is allowed, the journal, a lost
  result, code in texts), for taking them back («Вернуть как было») and for the
  look at a page after a write, read [references/ai-approval.md](references/ai-approval.md).
- For what a person of the client may see and do in a deal (a service): access
  areas and levels, roles, company-wide and deal grants, the owner of a
  personal deal, the `dealAccess` service and RBAC rule, deal resources from
  package providers (also those that never move), the code of a service type, tasks of a deal and client task visibility, managing it
  in the deal, company and client cards (openness, effective rights with
  their origin, composition, moving a resource), the «Каналы связи» extension
  point and the place of client subscriptions, read
  [references/deal-client-access.md](references/deal-client-access.md).
- For a public page of a SkeekS product built from the blocks and scenes of `skeeks/skeeks-brand` (what the site passes, pages without jQuery,
  the first screen where words become a site, cookies next to addresses of clients), read
  [references/brand-pages.md](references/brand-pages.md).
- For CRM entity words in the interface («Сделки» = `CmsLead`, «Услуги» =
  `CmsDeal`), what may and may not be renamed, and the shared «Услуги» admin
  menu group, read
  [references/crm-entity-names.md](references/crm-entity-names.md).
- For CRM contracts («Договоры», `CmsContract`): child documents, the stored
  status versus the shown state, day values and their time zone, the actions
  of `ContractService`, the snapshot of requisites, files with roles, marks in
  the client feed, visibility and the card tabs, the contract of a service
  (`cms_deal.cms_contract_id`), control lists of services without a contract,
  the daily job (auto-prolongation, reminders by `eventKey`), the numbers
  (the format of a kind, the counter locked inside the transaction of a
  creation, the hint, «Присвоить номер») and the short form «Новый договор»,
  read [references/crm-contracts.md](references/crm-contracts.md).
- For templates of contracts («Шаблоны договоров»): editions of a DOCX, the
  marks `${…}` and their one class, the provider of the data of a kind
  (`Skeeks::$contractDataProviders`), the check of an uploaded file (torn
  marks), the file generated from a template (in the request or by a job,
  replaced only when generated, fixed after a sending), «чего не хватает»,
  the additional fields of a kind (`${field.<code>}` — the standard related
  properties owned by a kind and saved with the contract; the pattern for
  «свои поля» of any CRM record), the PDF made from the generated DOCX (an
  external converter as a setting of the site and how any external program is
  run safely; the pair of files by a link; the inline preview), the
  permission and the file of an edition in the storage, read
  [references/crm-contract-templates.md](references/crm-contract-templates.md).
- For an ЭДО operator in any record or form (one list of codes for the CRM,
  how a value is stored and matched, our operator by default), read
  [references/edo-operators.md](references/edo-operators.md).
- For adding requisites (contractors) to a company, lead or other owner with
  INN deduplication and optional DaData, for «Актуализировать данные» (the
  empty fields of a contractor from DaData), and for records owned by a lead
  (phones, emails, addresses, links) and their transfer to a company, read
  [references/crm-requisites.md](references/crm-requisites.md).
- For background jobs, the queue, run history, progress reporting, resource
  locking, overlap and retry policy, domain run reports in the operation card
  (never a package `controllerMap` override), user actions on an external
  system (asked-for state shown at once, a coalescing job per resource),
  multi-step external creation with «Повторить» and «Убрать созданное», and
  the active-record base-class rules for high-write tables, read
  [references/background-jobs.md](references/background-jobs.md).
- For external payment attempt identities, ambiguous HTTP results and safe
  interactive retries, read
  [references/external-payment-attempts.md](references/external-payment-attempts.md).
- For applying payments to bills by amounts (one service for forms, API and
  gateways, old links without amounts, partial payment, client advance,
  splitting a bill between services, repeat protection, the «счёт оплачен»
  event for renewal, the payer of a bill = the payer of its payment) and for junction rows that carry data under
  `RelationalBehavior`, read
  [references/payment-allocation.md](references/payment-allocation.md).
- For durable receipt of external change streams, transactionally committed
  protocol cursors, receipt-versus-application boundaries and objects moved
  or deleted on the remote side without a change feed, read
  [references/external-change-streams.md](references/external-change-streams.md).
- For large resumable browser uploads, chunk identity, offset reconciliation,
  temporary-file safety and form integration, where the size and count
  limits of a file field are checked (the model rule at save, not PHP or
  nginx; `Cms::getUploadLimits()` for sections and elements, property
  limits in bytes), and for storing or serving non-public files (the CMS
  storage has no private cluster), read
  [references/resumable-file-uploads.md](references/resumable-file-uploads.md).
- For console commands that construct a web application to inspect routes,
  controllers or backend menus, read
  [references/console-web-bootstrap.md](references/console-web-bootstrap.md).
- For one code directory serving many sites with a database each (choosing
  the site before the application, every place where packages write files
  outside `@runtime` and how each is redirected, closing an API tool or an
  admin section by configuration, creating a user and signing in within one
  request, copying a database by queries, writing site domains by queries,
  certificates chosen by domain name), read
  [references/shared-code-installation.md](references/shared-code-installation.md).
- For API keys and other external-service secrets referenced by database
  records but supplied by project configuration, read
  [references/external-service-secrets.md](references/external-service-secrets.md).
- For creating content properties (характеристики) and their list values from
  migrations, scripts or API services — handler-owned type and settings,
  content/section bindings, shop flags, enum codes, a property kind from another
  package, required properties in the API — read
  [references/content-properties.md](references/content-properties.md).
- For a package's own table extending content elements (id = element id,
  cascade, delete hooks without changing cms, images owned by the element,
  protecting site edits of imported fields), read
  [references/content-element-extensions.md](references/content-element-extensions.md).
- For main and additional sections of publications and products, read
  [references/content-element-sections.md](references/content-element-sections.md).
- For component settings levels (default/site/user), which record
  administration edits and how programmatic writers must save, read
  [references/component-settings.md](references/component-settings.md).

For a complete backend UI implementation or migration, also follow the
installed package runbook at `skeeks/cms-backend/BACKEND_UI_GUIDE.md`. Treat
it as the final checklist for presentation mode, entity cells, model cards,
drawers, conditional assets, themes, verification and project/package
boundaries.

Add future cross-section contracts as focused files under `references/`. Keep this
main workflow concise and do not duplicate the same contract in multiple
references. Record a mechanism only after implementing or verifying it.
Executable source remains the final source of truth.

For SQL conditions in per-model permission checks, follow
[model-access-queries.md](references/model-access-queries.md).

For grouped SQL queries that must work both on MariaDB and on MySQL 8
(`ONLY_FULL_GROUP_BY`), read [sql-group-by.md](references/sql-group-by.md).

For task status transitions, timer side effects, the start of a task
(fixed or planned, TaskPlanner), reminders, tasks made automatically by a
package event, task comments/results and API integration, read
[task-workflow.md](references/task-workflow.md).

For discounted storefront prices, totals for selected quantities and the one rule of
whether a product can be bought (cart, one click, checkout), read
[storefront-pricing.md](references/storefront-pricing.md).

For a product card in a list, slider, comparison or block (price, discount, stock,
button, ready set for a custom template, product blocks and their buttons, when a
ready card may be stored), read
[storefront-product-card.md](references/storefront-product-card.md).

For storefront profiling, HTML compression and product-list query batching, read
[storefront-performance.md](references/storefront-performance.md).

For merged css/js files of pages (assets-auto-compress): content names, usage
marks, cleanup by retention and why deploys produced copies, read
[compiled-assets.md](references/compiled-assets.md).

For carrier callbacks, shared automatic delivery recalculation, server-owned
quote freshness, checkout verification and cart totals, read
[storefront-delivery.md](references/storefront-delivery.md).

For schema.org markup of product cards versus section/filter listings
(CollectionPage, ItemList, no Product on listings) and product card meta
tags (own fields, content templates, `ProductMeta`), read
[storefront-structured-data.md](references/storefront-structured-data.md).

For asynchronous storefront search, suggestion visibility, session locks and
read-only price context, read [storefront-search.md](references/storefront-search.md).

For ecommerce dataLayer events, the single purchase source, order-item product
lines and fractional quantities, read
[storefront-ecommerce.md](references/storefront-ecommerce.md).

For canonical URLs, noindex of empty listings, stock-aware sitemap exclusion,
the sitemap job and the shop 404 page, read
[storefront-indexing.md](references/storefront-indexing.md).

For the active theme of a site (one per site, `CmsTheme::activate()`,
`cms_theme_activate`), settings stored per theme, the Unify minimal assets
mode (no fancybox, galleries by the site's own script) and default templates of
a package for element and section pages that a theme overrides, read
[site-themes.md](references/site-themes.md).

For live data in the text of pages (`<sx-block>`, `skeeks/cms-site-blocks`), the output point of trusted HTML
`Skeeks::trustedHtml()` that theme and project templates call, live data in titles and descriptions (`Skeeks::metaText()`), a data source of a package, fields, link properties and header parts of another package, change sets of a site (drafts published and
returned together, `change_set_id`), an own page of a record, of a brand or a collection, portions of a list ("show more"), the header and the footer by templates of the site (`Skeeks::$siteAreas`) and a page shown with drafts, read [site-blocks.md](references/site-blocks.md).

For phones, emails, addresses and social links of a site shown to visitors (hidden ones, an address without a point, who may read all of them), read
[site-contacts.md](references/site-contacts.md).

For the history of texts of sections, records and themes (`siteRevisions`),
changing a piece of a text, returning a former one over later changes and the
64 KB of theme settings, read
[site-revisions.md](references/site-revisions.md).

For link previews in messengers and social networks (the generated og:image
card of pages without their own picture, its cache and the site style), read
[link-preview-card.md](references/link-preview-card.md).

For legal documents of a site (`legal` component, the separate consent
document), consent checkboxes in forms, cart, «Купить в 1 клик» and login, and
Google fonts served from the site itself (`localFonts`), read
[site-legal-152fz.md](references/site-legal-152fz.md).

For a standalone page where one click of a signed-in user grants access or
confirms a prepared action (GET never acts, a signed request, CSRF, no
framing, no site counters, the guest return), read
[standalone-confirmation-pages.md](references/standalone-confirmation-pages.md).

For the external links transition page `/~redirect` (signed links, allowed
schemes, confirmation for unsigned links, noindex), read
[external-links-redirect.md](references/external-links-redirect.md).

## Client-facing release notes

Write release titles, descriptions and changelog entries in Russian, using
plain language that clients can understand. Explain the visible improvement
or fixed problem. Keep implementation details, internal filenames and test
reports out of client-facing notes unless they help the client use the update.
## Validate shared changes

Verify in proportion to the blast radius:

1. Run `php -l` for every changed PHP file.
2. Run the narrowest available package tests or a deterministic runtime smoke
   test.
3. Exercise both old default behavior and the new opt-in behavior.
4. For UI work, test regular and privileged users, empty and populated data,
   active filters, simple controllers and multi-action controllers.
5. Check light and dark semantic variables when adding reusable CSS.
6. Recheck Git diff and do not stage or commit unrelated work.

For image preview encoding, explicit/default quality and unchanged binary
responses, read [references/image-preview-response.md](references/image-preview-response.md).

For storefront buyer contacts, authenticated checkout, final form submission,
required-field scenarios and customer notification tests, read
[references/storefront-contacts.md](references/storefront-contacts.md).
