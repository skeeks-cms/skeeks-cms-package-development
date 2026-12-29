# Several executors of one SkeekS AI service

Verified 2026-12-29 against branches `two-servers` of `cms-ai-service` (`Servers`, `ServerCheck`, `ExecutorClient`, `RunJobHandler`, `ClientQueue`), `cms-ai`
(`ChatStoreController`), `cms-skeeks-site` (`SitePasses::place`) and `skeeks-ai-runner` (`src/executor/draw.mjs`, `src/images/executor.mjs`): `servers-stand` (52),
`draw-scenarios` (36), and two real executors with the real queue and the bridge over HTTP on a stand. Not run: a second machine of production. The opposite case — one
executor for several services — [ai-executor-services.md](ai-executor-services.md). Settings and the order of connecting a server — README of `cms-ai-service`,
«Несколько серверов».

## A client's service lives on one server

- Files, history and the engine's session are where the run is, and only the executor can count the place of a service: so a **service**, never a run or a project, is
  assigned to a server. The CRM stays one: sign-in, units, conversations, the pointer of files, who lives where.
- `main` is always there: `executorUrl` with `bridgeKeyFile`. It is the studio's: projects of employees, subscriptions, everything that belongs to no project (limits of
  connections, talks with guests). NULL in `cms_ai_account.server` and `cms_ai_run.server` is `main`, so nothing is migrated and one server works as before.
- **One class answers where**: `Servers::ofProject()`, `ofDeal()`, `ofRun()`. A run keeps the server it was made on. A code that is not in the settings is no server
  and never falls back to `main`: its files are not there, and folders made on the wrong machine would hide it.
- `ExecutorClient` takes the server as its last argument. With several servers a request to `/workspaces`, `/store`, `/spaces` or `/trash` without one throws: a forgotten
  call must not reach `main` in silence. A new call goes into the list of `servers-stand`.
- Whatever compares records with «what the executor has» (trash, store, orphan drafts) does it **server by server**. The trash list of one server says nothing of an entry
  on another; compared together, it would be marked as removed for good.

## Keys

- Each server has a key of its own. At the bridge the key names the server, and a run opens only to its own one, with a right link key too. The same key at two servers
  closes the second. Without a link key only `main` is let in.
- Data the CRM encrypts for itself (keys of runs and sites) stays with the key of `main` (`RunCredentials::key()`); requests carry `Servers::key($code)`. Two uses of
  what used to be one key.

## A dead server holds nobody

- The lane `ai-agent` may have one worker, so every wait for a dead machine is a wait of everybody. After a failed connection the server is left alone for 15 seconds
  (`silent_until`, in the database: jobs are separate processes). Never written inside a transaction.
- «Connected» over https is a finished TLS handshake (`CURLINFO_APPCONNECT_TIME_T`), not an open port: a gateway may accept TCP for a machine that is gone.
- First runs of a silent server wait without spending attempts of the job; places, the line and its lock are counted per server; a build of a site waits only for builds of
  the same server.
- A new service goes only to a server heard of lately by the check. None — the service is made with an empty server, the person is told «начнём чуть позже», the
  administrators are notified, the next order tries again. By hand the server is changed only while the service has no project, under the lock every new project takes too.

## Servers in different countries

- The country is a property of the server and is written down with the service when it is made. No room at home — the service waits; it is never placed abroad by itself, because
  the client has agreed to where his files are. Several countries and no `client.country` in the settings — nobody guesses. An employee may choose another one while the
  service is empty.
- What the assistant says of where the files are follows from the country of the service's own server. Not named — no country is told.
- A model is offered to a client only when his server has it (`ClientModels::all()`; `configured()` — by the settings alone, for choosing a server).
- The address of the gateway of models belongs to the executor's settings, the CRM keeps its name with the server: a second gateway is an addition, not a change.

## Pictures from the machine that has the subscription

- A provider `executor` beside `codex` (remote: `check()` and `draw()` instead of a launch). The machine with the subscription lists who it draws for (`draw.clients`), each
  with a key that opens `/draw` and nothing else.
- Over the link go the words, the proportions and the samples; no number of a run, chat, project or person, and no words in a journal. Both sides forget the request at once.
- The asking side makes the number of the request, so a lost answer is asked again and never drawn twice. A request nobody asks about is stopped.
- Counted once, where the picture arrives (`usage.images`); the permit of the CRM is given back when it does not. What is left of the studio's connection travels back
  with the picture and reaches `EngineLimits` under the name of that connection.

## The shared gateway of models

Verified 2026-12-29 against the local package `skeeks-ai-gateway` 0.1.0 (45 scenarios, the installation in a container), `sandbox/gateway.mjs` of the executor (20) and
`Gateway` of `cms-ai-service` (16); the whole way with the real Claude Code 2.1 and a fake supplier: tokens and units of the run, of the ledger and of the debit were equal.
Not run: the real supplier, several machines.

- Keys of suppliers live in the gateway only; an executor has a key of its own that is taken away by a line of settings. Only API keys: subscriptions never go through.
- A request needs both: the executor's key and a **pass** of the run signed by the CRM (ES256, so a gateway holds only the public half) for this very executor. The engine
  sees neither.
- The number of a request is made by the asking side and is unique for good: in the gateway, over its restart, and in the CRM over two gateways. That is what makes the
  ledger fit for a debit.
- The bound is checked and the reserve taken in one step without an `await`; the line «open» is on the disk before the supplier is asked. Streams that break are counted by
  what has come, a request without a single number — by its reserve.
- A spare gateway is asked only when the first one surely has not taken the request (no connection, or `X-Skeeks-AI-Failover`). An answer that has begun is never repeated.
- A bound of ours is its own reason (`spend`), not a limit of the supplier: otherwise one client's bound would close the connection for all.
- Refused by the supplier at the first request, Claude Code still reports one turn and an answer without tokens. It is no call of the model: taken for one, the CRM debits
  the minimum by time for nothing.
- Versions are in the address (`/v1/…`); the caller of the second kind, a program on a person's own computer (`/v1/app`), is refused in words until it has a sign-in of its own
  and is debited by the ledger. Clients without local work (a web page, a phone) talk to the CRM and never to the gateway.
