# One SkeekS AI executor for several services

Verified 2026-12-21 against `skeeks-ai-runner`, branch `multi-service` (`src/executor/config.mjs`, `executor.mjs`,
`run.mjs`, `agent.mjs`, `backup.mjs`, `workspace/storage.mjs`, `ops/install.sh`; `tests/services-scenarios.mjs` — two
fake services with the same project, chat and run numbers). Folders, store and trash — [ai-storage.md](ai-storage.md),
[ai-lifecycle.md](ai-lifecycle.md); runs and the bridge — [ai-engine.md](ai-engine.md) «Runs and events».

## Who talks to an executor

Only central SkeekS AI services (`cms-ai-service` of the main CRM, a development stand) call an executor. Client
installations of the CRM talk to their central service, never to an executor directly. So an executor serves a few
services — not one per client — and a stand with a copy of the main database (the same numbers of projects, chats
and runs) can run on the real executor without touching the main CRM's data.

## The contract

- **Settings.** `service` (one, the old form, named `main` unless given) and/or `services: [{id, url, bridgeKeyFile,
  allowedTargets, maxConcurrent}]` (`id` required); the old single `service` keeps working unchanged. Two services with the same key, the same key file, the same id or a shared target are a settings
  error (exit 78), the key values never printed.
- **A request is its key's.** The bridge key in `X-Skeeks-AI-Bridge` names the service; no service's key — 403.
  Everything behind the key check (runs, `/workspaces`, `/store`, `/trash`) sees only that service's runs and folders.
  A new HTTP point that touches runs or folders takes the request's service, never the main one. `/control/*` stays
  local-only and acts on every service.
- **A run is (service, number).** The same number at two services is two runs: a delivery of one never fences or
  stops the other, `GET /runs/{n}` answers each about its own. A run keeps its service: every bridge call goes back to
  it with its key and the token of its own employee; the target is one of its own `allowedTargets` (else 422).
- **Folders per service, placed by name.** The service named `main` stays in `workspaces.root` — adding a service
  moves nothing on the machine. Every other one has `<root>/services/<id>/` — by its name, never by its place in the
  list, so removing one service from the settings never shifts another's folders — with its own `projects/`, `chats/`, `store/`, `archive/`,
  `trash/`: a separate `Workspaces` instance, so locks, chat gates, quotas, the two-pass store cleanup and the trash
  are its own too. The binding of a chat to a step engine's folder is unchanged for `main` and includes the service's
  id for any other.
- **Shared by the machine.** Engines and their subscription sign-ins, the browser, the picture queue, the launch
  environment, `runs.maxConcurrent`, the disk check and one backup of the whole root (`services/*` by the same
  include and exclude rules; the restore test names another service's project `<id>/<project>`). Each service has its
  own share of simultaneous runs (`maxConcurrent`, at most `runs.maxConcurrent`; a stand gets 1); over it — 429 «busy».
- **Visible without keys.** `/health/ready` lists `services: [{id, url, main, runs, maxConcurrent}]`; `check` prints
  every service with its CRM, targets, share and folders; journal records carry `service` once there is more than one.

The CRM side (`cms-ai-service`) needs nothing for this: it already calls the executor with its own key and addresses
folders by project and chat only.
