# Engine step contract for SkeekS AI

## Token usage

An engine step may return `usage` in one shape: `input` (including cached input),
`cached`, `output`, `model` and, when the vendor reports it, `costUsd`. The service sums
the steps of a run and reports the total with `agentFinish`. The site stores tokens, model
calls, tool calls and the model on `cms_ai_run`; the reference cost is the engine's own
figure when every call reported one, otherwise the price of `ModelCatalog`
(`params cmsAi.models`, USD per million tokens), otherwise null. A cost is a reference,
not a bill. Reports group runs by chat, project, employee and installation.
The engine's own figure is accepted only from a program at its own provider; through another provider's gateway or
by a subscription the executor sends none ([ai-folder-engines.md](ai-folder-engines.md), «Failures and usage»). A failed,
stopped or expired run carries its usage too.

### Usage limits (verified 2026-12-20, branch `z4-limits` of cms-ai-service and cms-ai)

Limits are counted in units that do not need a price: runs and tokens, where limit tokens are input without the cache
plus output (`tokens_input - tokens_cached + tokens_output`; `cached` is a part of `input`). One class owns them —
`UsageLimits` of cms-ai-service, from `params cmsAi.limits` (`user` and `project` = the site; `runsPerDay`,
`tokensPerDay`, `runsPerMonth`, `tokensPerMonth`, `parallel`; absent or zero means no limit, nothing is limited by
default). Every run of the site counts by its creation time, whatever its result.

- The check stands only before a **new order** (`ChatApi::send`), after the lookup by the repeat key and before
  attachments leave for the executor: a repeated accepted message gets its run, never a refusal. A confirmation, the
  follow-up of a message added during a run and a working run are never refused or cut off. Any new entry point that
  creates an order calls `UsageLimits::ensure()`.
- The refusal is 429 with the employee's text: which limit, used of limit, the reset («завтра в 00:00», «1 января в
  00:00», the application time zone). It writes nothing.
- Tokens of a run are known only at its end, so a working run counts as one run with no tokens; `parallel` bounds the
  overshoot. Billing, tariffs and top-ups belong to the unit account of a service, not to these limits
  ([ai-units.md](ai-units.md)); the limits stay as a safeguard in tokens.
- The window learns a spent limit before sending (`limitNotice` of the chat state); «Расход» shows `usage.limits` to
  everyone and `usage.limitsByUser` to an administrator.

### Limits of a connection (verified 2026-12-24, branch `engine-limits` of cms-ai-service and cms-ai-client)

The provider's own limit of a connection is common to employees, clients and pictures. `EngineLimits` of cms-ai-service owns it; it
never mixes with units or `UsageLimits`. Contract: `agentFinish.limits` [{window (minutes), usedPercent, resetsAt|null, at, engine?}] and
`agentFinish.limitReached` {resetsAt|null, scope?: "model"}.

- The report is checked field by field and kept after the commit of the answer: a deadlock or a fault there must not take the answer
  with it. The newest `at` of a period wins; a period whose time has come shows no per cent.
- Only a refusal (`limitReached`) closes, never 100 % in a report: with `scope: "model"` the model of the run, otherwise the whole connection.
  The model is the one chosen in the chat, else `usage.model`; a refusal of a run without a choice also closes every chat without a choice (`unchosen`),
  since the default model may have no name in the settings. The server asks twice: when
  an order or a confirmation is taken (429) and in `RunJobHandler` before the first delivery (closed without the executor and units). A run
  refused in the middle keeps its draft and usage; reverts go on.
- It opens by the named time (half an hour when unknown, past or beyond a month), by a newer report or a run that worked while no period is full,
  or by an administrator (`lift`, POST, journal). A refusal of a run begun before that lifting is late and closes nothing.
- The reason and the per cents are an administrator's: an employee reads which engine is closed and what else he may take, a client only when to
  come back. The executor's own text of a refusal is never shown. One notification for one closing.
- The window gets `engineLimits` by engine or `engine|model`, for a client by the code of his model, with the seconds the words stay true.
- People to warn are those with the administrator's right: the owner has the role `root`, not `admin`, and `getUserIdsByRole()` of Yii
  fails on the CRM's `auth_assignment` (`cms_user_id`). `EngineLimits::administrators()`.

### What is left of a connection, asked without a run (verified 2026-12-26, branch `limits-fresh` of skeeks-ai-runner and cms-ai-service)

- The service asks (`EngineCheck`: the job `cms-ai.limits` and a button), the executor answers `POST /limits`; it has no timer of its own, so
  several services share one check and its short-lived answer. An executor that does not know the point answers 404 and the old way goes on.
- Only a way the supplier itself offers, never a model call: a documented command of the unmodified program (`usageCheck` of an adapter: Codex
  `app-server` `account/rateLimits/read`, `agy usage --json`) or a documented balance address of the same host as the key's `baseUrl`. Nothing of
  the kind — `unsupported`, said so on the page. An address found in a program's sources is not an offer.
- A check is not a verdict: it neither closes nor opens a connection and never replaces a newer report; a failure keeps the former figures with their
  time. Our own runs, tokens and cost stand beside what the supplier told and are never shown as what is left.
- State, a reason from an own list, per cents and amounts with a currency are kept; words of a supplier are not, neither in a journal nor in the database.
- Runs come first on a small machine: programs are asked one after another within one term shorter than the service's wait, and not at all while runs
  take every place (`busy` — the former figures with their own time, not a failure).
- A program checked with a copy of the sign-in gets time to end by itself after its answer: a renewed sign-in must be copied back. Several launches hold
  copies of one sign-in at once: returns stand in line and the file **renewed** last stays (`login.mjs`; mtime of the renewal is kept), not the one returned last.
- A warning about a level (money below a threshold) is told when the level gets worse and forgotten only above the threshold, not on every check.
- The backend list action shows no session flash: a button of a block on it says its result in the block.

### What clients work on (cms-ai-service 1.33.0, skeeks-ai-runner 1.25.0)

A subscription is the studio's own: other people's orders go by a key. `cmsAi.client.engines` names the connections of clients and stands above the models.

- Choosing a model is not the only way a run gets an engine: a chat keeps its own, a confirmation and a message added on the way go on with it, a queued run
  was written earlier, a special work (`RunWork::engine`) brings one from the settings. So the list is asked in `ChatApi::createRun` (the last word) and before
  every hand-over in `RunJobHandler`, not only where models are offered. In `followUp` it is said in the chat, never thrown: that is the transaction that saves an answer.
- A supplier may take a picture for a model without sight and put a line in its place, without an error; the model then describes what it has not seen. The service
  sends a chat with the person's picture to the seeing model of the same engine (`pictures` of the row, `ClientModels::forFiles`), and all later orders of the chat too.
  The executor tells such a model so and takes pictures out of tool results (`src/folder/sight.mjs`): screenshots never reach the service's choice.
- One generator of the executor draws for every engine; the built-in means of the engines are off (Codex `image_generation = false`, `agy` by the hook, Claude Code has
  none). What a run of a client may draw is told at its start (`ClientPictures` → `agentStart.pictures {left, why}`): the least of his units, his day, the day of all
  clients and the share of the studio's connection left to them. An order is taken with any balance above zero, so without it a picture made a debt.
- The limit of a day in money (`ClientSpend`) counts what is spent and an estimate for every run still working, and is asked before a newcomer's gift is made. A
  balance check closes nothing by itself; for clients «the supplier takes no requests» refuses an order before it is written.
- An answer holds 20 000 characters on both sides (`src/executor/answer.mjs`, `RunBridge::ANSWER`; the column is `text`, 65 535 bytes). Raise the service first:
  an older one cuts the end of a longer answer, where the lines of the program stand. A longer text ends at a word and says it is not whole.
- Numbers of a service come from one place (`ClientTariff`, cms-ai-service 1.34.0): its own in `cms_ai_account`, else of its tariff (`cmsAi.units.tariffs`, keys `parallel`,
  `pictures`), else the usual one. A service that is over or off has the usual one. All people of a company share them.
- Whose turn it is among clients — `ClientQueue`, asked before every hand-over. `cmsAi.client.parallel` is less than the executor's `runs.maxConcurrent` and than the
  `maxConcurrent` of this service there (two settings, raise both): the difference is the studio's place. One service never takes all places, so with two places a
  tariff of 3 or 7 still leads one run: a number on a price page needs places at the executor.
- A picture is taken before it is drawn and given back when it has not come out (`agentPicture {take|back}` with a token, table `cms_ai_picture`): a count at the end of
  a run let two runs draw above the limit. The service goes out before the executor.
- The place of a service (`storage`, megabytes; cms-ai-service 1.35.0, skeeks-ai-runner 1.27.0) is counted by the executor, which writes the files; whose the projects are only
  the service knows. So it names the space before EVERY write (`ClientStorage::name`, `PUT /spaces/<service>`) and at the start of a run (`agentStart.space`): a new way to add a
  file of a client must call it. The history of Git and the trash are kept apart from «taken»: what a person deletes is free at once. A draft of a chat is a copy of the project's
  files and takes place of its own.
- A chat is seen and deleted by its author alone. The one exception (`ClientLeft`, cms-ai-service 1.37.0): chats of a person without access to a company's service may be deleted, never
  read, by whoever has full access to it; access and the number shown are asked again under the lock. `ChatApi::erase` checks no owner: only a caller that has may use it.
- Chats and files of a service whose term is over (`ClientCleanup`) are off until `cmsAi.client.cleanup` has both `delete` and `since`. Whatever keeps data of a client by a project
  or a chat must be removed there too (`erase`) or by `RunWork::forget`.

The executor's test engine (`test`, `test-<profile>`) is never a profile of an installation by being listed in
`cmsAi.engines`: `AiAccess::engineKeys` drops it unless `cmsAi.testEngine === true` (a stand set up for checks), so no
right, no window and no order can reach it by default (verified 2026-12-21, `chat-api-stand`).

An engine profile added to `params cmsAi.engines` needs `rbac/init`: its permission is created only there
(`AiAccess::rbacConfig`), never on the fly from a request that checks access. Until then nobody is offered the
profile and an administrator's chat window names the profile and the command (`setupNotice`).

## Model, effort and context

Models of an installation live in `params cmsAi.models`, each with `engine` (the engine
key before the profile suffix: `codex`, `claude`, or a whole profile: `claude-kimi`),
`efforts` and `context` (window in tokens). A profile that has models of its own offers
only them (`ModelCatalog::forEngine`): a profile of another provider run by the same
program must not list the family's models, the provider refuses them. `engineModels`,
`engineEfforts` and `engineContext` are read by the profile first, then by the engine
key; `cmsAi.engineTitles` names a profile in the window. The window offers no «default
model» option when a profile has exactly one model.
The window of a chat is not the catalog's (verified 2026-12-26, branch `big-context`): the executor gives every program the largest one the model and the
program take and reports `usage.context` {window, compactAt, source}; `context` of the catalog answers only when nobody has told. A window is raised only by a
published number of the supplier or a setting: Codex cuts the excess itself, the others would believe a wrong one. Some suppliers count the whole of a call above a
bound at another price: `long` {from, input, cached, output} of the catalog row, `agentStart.context.longFrom` → `usage.long` (a part of the usage, not an addition) →
cost, units and the estimate after a break. «Сжать» is one launch with a low point of folding up, not a command of a program: it works for every program that has the point.
A session of a program may keep its first model whatever its settings file says (Codex since 0.178): an adapter names the model in the command of every launch.
A chat stores its model and effort; the service checks them against the catalog
and passes them to `runStep({…, model, effort})` of every engine. An engine without a
choice uses its profile default. A step's `usage` and the service's own parts
(rules, catalog, skills, attachments, conversation, tool results) are saved as the run's
`context`; the chat API derives the panel «Контекст» from it, the same for every engine.
The context is the size of the **last model call** (`usage.context.lastInput`), never a sum: a remainder of a launch's
totals (Claude's result line) or a session's or turn's totals (Codex) is not a call. The model's window comes from the
catalog (`models.<id>.context`, `engineContext`) and, without it, from what the engine reported (`usage.context.window`:
Claude Code `modelUsage.<model>.contextWindow`, Codex `model_context_window`), marked `windowSource: engine`. A run
without a known size shows «нет данных», not 0; a new chat in the window shows nothing of the previous chat (verified
2026-12-21, branches `pre-release`).

This file describes the step mode of the engines (the fallback). The folder
mode — the engine's own program in the chat's draft — is
[ai-folder-engines.md](ai-folder-engines.md).

## Stateless engines, capabilities and refusals

An adapter may declare `stateless: true`: the service then passes no session ID and sends
the request, the steps of this run and the recent conversation with every call. An adapter
declares what it supports in `capabilities` (tools, images, sessions, effort, usage, cost).
An error with `engineFailure: true` is a refusal of the engine or its provider (a spent
limit, 429, an unavailable model): the executor finishes the run as failed with that message
instead of letting the job retry, and never switches the chat to another engine.

A CLI engine on the executor host (OpenCode, `opencode-engine.mjs`) runs with its own home,
config, data and temporary folders and with all of its own tools denied. With the host's
folders it would take the host user's permissions and providers and send that user's
global `CLAUDE.md`, `AGENTS.md` and skills to the provider. The model returns the same JSON step
through stdin and stdout; CRM tools and confirmations stay with the service.

## Project files in the CRM (verified 2026-12-20, branch `crm-files`)

Files never live in the service database. `cms-ai-service` (`Workspace`) is the only way
to them: it checks the employee's rights for every operation, checks the relative path,
then asks the executor (`ExecutorClient`, bridge key, project and chat — no machine path)
and keeps a pointer.

- Rights: `Projects` of `cms-ai-service` — members of the project, [ai-projects.md](ai-projects.md).
- The pointer `cms_ai_workspace_file` (path, size, kind, git id, who changed it: employee,
  chat, run) is updated from the `changes` of every executor answer and reconciled with the
  executor's full list whenever the project list is opened; with the executor down the
  window shows the pointer marked offline. A draft is never indexed in the database: the
  chat keeps only its state (`workspace_base/head/changed/state`) from `workspaceIndex` and
  from the `draft` of transfer and refresh answers.
- Attachments and screenshots are bytes in the executor's store (`PUT/GET /store/{project}`,
  content-addressed key `<project>/<sha256>`); `cms_ai_attachment` keeps name, size,
  sha256, mime, kind and the key. A message's files are stored before the message is
  written; an unreachable executor refuses the message. Answer files come in
  `agentFinish.attachments` as keys: the bridge accepts only a key of the chat's project
  with the same sha256 and a plain name. Show inline only raster images.
- An agent's proposal to transfer (`agentFinish.transferProposal`) waits on the chat
  (`transfer_proposal`); the employee's button runs the same `Workspace::transfer` with
  the same right check. The executor never transfers by itself.
- Transfer takes chosen files and a decision per diverged file; a divergence answer names
  who changed the file in the project (a name, the employee's own chat by title, «another
  chat» otherwise).

Quotas, retention, the store's cleanup and the daily reconciliation — [ai-storage.md](ai-storage.md). Deleted chats,
the project trash and moving bytes out of the database — [ai-lifecycle.md](ai-lifecycle.md). No attachment
bytes live in the database (`cms_ai_attachment.content` was dropped in step З1в-7).

Project rules and skills follow the same split: `ProjectRulesStore` in the service reads
and saves them (revision check, skill format, every edition kept) and serves the SkeekS
rules and shared skills of its `knowledge/`; `cms-ai` (`ProjectKnowledge`) checks only the
administrator right.

## Working folders (skeeks-ai-runner, src/executor/workspace)

Project and chat files live in real folders on the execution machine, not in the
service database. A folder is the executor's concept: the service addresses it
by project and chat (`workspace` of the delivery) and never stores or sends a
machine path; the root is the executor setting `workspaces.root`.

- A project is a bare `repo.git` (branch `main`) with its work tree `current/`,
  written only by the executor. A chat's draft is a separate clone (no hard
  links) on branch `chat/<chat>`, with its git dir outside the folder the engine
  works in; the executor always passes `--git-dir`/`--work-tree` and runs git
  without system or user config, hooks, fsmonitor or autocrlf.
- A run holds its chat's draft: runs of one chat go one after another; transfer,
  refresh and uploads into a busy draft are refused. Before the steps the draft
  is prepared (created, a crashed run's leftovers committed as interrupted, a
  draft without own changes fast-forwarded to the project); after them one
  commit per run, authored by the employee. A graceful release commits nothing.
- Transfer (draft to project) and refresh (project to draft) treat the same file
  changed on both sides as a divergence reported per file; the caller repeats
  with an explicit resolution. Different files merge without questions.
- Paths from outside are relative and checked before touching the disk; no path
  component may be a link, and links an agent created are never committed
  (git on Windows walks into a junction) nor followed. Project files are read
  from git objects.
- The executor reports the run's changes through the bridge (`workspaceIndex`:
  relative paths, sizes, git ids); file operations of the service window are
  executor HTTP endpoints called by the service after its own rights check.
- Divergence means different contents, not only «changed on both sides»: a file
  the project already has the same way (transferred earlier by a selective
  transfer) is neither diverged nor transferred again. A selective transfer
  (`files`) is a commit of those paths on top of `main`; the draft keeps its base
  and its other changes.
- A chat's attachments are put into the draft as `.attachments/<id>-<name>`
  before a run; the folder is excluded by the draft's own `info/exclude` (a
  pathspec exclude fails when `.gitignore` already ignores the path) and is never
  listed, archived or transferred.
- The engine gets `{draftDir, projectDir, engineDir, gitDir}`; the run
  environment (isolation) decides how they are mounted, the folder module does
  not depend on it.

## Runs and events (API v1, cms-ai-service)

Chats, messages, attachments, runs and run events are tables of `cms-ai-service`
(`cms_ai_chat`, `cms_ai_chat_message`, `cms_ai_attachment`, `cms_ai_run`,
`cms_ai_run_event`). The client never waits for the engine inside a request:

- `ChatApi::send()` stores the message and creates a run with a client key;
  a repeated key returns the same run. A chat is created only with its first
  message, so empty chats do not accumulate. One active run per chat.
- Every run is a `cms-ai.run` cms-job. The handler stores a new lease on the run and
  posts the run, chat, lease, project, target and time limit to the executor service
  (`skeeks-ai-runner`, `POST /runs`) with a REST token of the run's author; the executor
  answers at once and the job observes the run by requeueing itself (see
  [background-jobs.md](background-jobs.md), «Observing external work with its own lease»).
- The token is issued in the author's web request by `RunCredentials` for the
  REST resource (`cmsMcp->restResourceRoute`; the OAuth server's first resource is
  MCP), lives one hour, is stored encrypted on the run and revoked when the run
  finishes. One installation OAuth client `skeeks-ai-service`; no dynamic
  registration and no interactive sign-in for the panel.
- The executor reports through the bridge (`RunBridge`: start, event, heartbeat,
  claim write, write result, release, finish). Each call is checked against the
  run's current lease (not the job's: the job is requeued between observations)
  and the run's author, and renews the run's contact time. A closed run answers
  `done`; an older lease gets 403 and its executor stops. Events and heartbeats
  return the stop request; the executor aborts the current engine step. A queued
  run is cancelled at once. Without contact for its limit the executor stops and
  writes nothing more; the service redelivers or closes the run with a reason.
- An answer the CRM could not save is handed over again, never worked again (verified 2026-12-21, branches
  `prod-fixes`; skeeks.com saw a run done three times, ~250 tool calls, when emoji hit a utf8 column). `agentFinish`
  is repeatable: a closed run answers `done`. The bridge saves the answer in a savepoint; a failure keeps the run open,
  counts it in `state.answerRefused` and answers `{accepted: false}`; the third refusal (`RunBridge::ANSWER_REFUSALS`)
  closes the run with «CRM не смогла сохранить ответ SkeekS AI…» and the reported usage. The executor repeats the same
  answer on a network failure, 5xx or `{accepted: false}` after `runs.finishRetrySeconds`; an answer never taken makes
  `GET /runs/{run}` say `answer: "rejected"`. The observer closes a run with `answerRefused` or such a status with that
  reason and never redelivers it: a redelivery means the engine does the whole work again.
- A run lasts up to the project's time limit (60 minutes, up to 120). The token
  lives for the limit plus an hour of queue time.
- A confirmation is a new run for the same user message with the pending step
  in `confirmation` (request key `confirm|<pending id>`); rejecting clears the
  pending step without a run.
- `ChatApi::reconcile()` settles a run whose job ended without the executor's
  answer, so a chat never stays busy.
- Clients read `events(chat, after)` by the event ID cursor; attachments are
  served by the site directly, never through the executor (nested
  site → executor → site requests exhausted the PHP pool).

The service loads the configured adapter. An adapter exposes a stable engine ID and an asynchronous runStep method. The input includes the stable chat binding, the engine's opaque session ID (null on first use), the current turn, optional image, visible history, original request and results of prior steps in the request. The output contains the session ID (null is supported) and one step. Supported steps request a schema, execution, skill, attachment or answer. A clarification is an answer in the chat.

The service validates the returned step and keeps authority for REST calls and confirmations. Once a session is bound to an engine and chat, the next step must return that same session ID. The site's authenticated chat store binds a session once per pair of chat and engine. Legacy Codex bindings preserve both the session ID and the working-directory binding derived from the resource and chat ID.

Implementation entry points: engine.mjs and src/executor/agent.mjs in skeeks-ai-runner (the executor service, configured by one JSON file), RunJobHandler and RunBridge in cms-ai-service, and ChatStoreController in cms-ai. The SkeekS rules and shared skills stay in cms-ai-service and reach the executor in agentStart.

An engine can return a background step. The service queues the originating chat message. The worker resumes the same engine session under the employee’s REST authorization. A proposed mutation stays pending in the chat until confirmed. Each confirmed operation is claimed once before execution. If a worker loses the response before recording it, the retry asks the employee to check the result.

For draft layout checks the site authorizes the draft against its REST tool and the chat's site, then issues a short-lived preview grant bound to that site and section. The service fetches the guest storefront rendering using the grant and supplies it to an isolated browser. The engine receives the screenshot and DOM measurements. Persist the screenshots as private assistant message attachments in the same transaction as job completion.

Interactive preview opens a fresh guest browser for each capture. A click names a unique button by its accessible name. Capture the resulting viewport without scrolling back to the content. For disclosure controls report the expanded state and visible links alongside the screenshot. Browser requests for site assets carry no preview grant or employee credentials.

A provider credential profile that uses a different session store has its own engine-session key. Bind credential selection to the authenticated owner and the selected chat on the server. Keep provider credentials out of CMS snapshots and model prompts.

Persist the selected engine profile when creating the chat. Interactive and background runs resolve that stored profile under the current authorization. Keep the transcript readable if the profile becomes unavailable; switching providers silently would start a different session.

For published sections the authenticated store resolves the section in the current site and returns the storefront path. Fetch the local guest page without credentials. A gateway profile may use the shared browser and attach images to the chat while receiving only layout measurements.

Шаблоны для новой страницы подбираются по опубликованным разделам текущего сайта, доступным сотруднику через REST. Запись полей в CMS и видимость их значений в выбранном шаблоне проверяются отдельно. Браузерный воркер может проверить фразу в отображаемом тексте на каждом размере экрана.
