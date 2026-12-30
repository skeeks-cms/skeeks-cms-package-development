# Engines that work in a folder (skeeks-ai-runner)

Verified 2026-12-20 against `skeeks-ai-runner`, branch `engines-folder`
(`src/executor/folder.mjs`, `src/folder/`, `src/executor/mcp.mjs`,
`src/executor/tools.mjs`; `tests/folder-scenarios.mjs`: 46 checks without
isolation on Windows, 49 in the closed environment in WSL). Real programs:
OpenCode 2.4.6 (free model) end to end without isolation; Codex by a
subscription sign-in — 0.145 in the closed environment in WSL (a file by its own
tool, shell commands, read-only git, a CRM read through MCP, session resume in
the next run) and 0.179 on Windows (MCP reads, a pending write; no file writes:
its own Windows sandbox was not set up); Claude Code 2.1.353 against a fake
Anthropic provider behind the key gateway. Not run: Claude and OpenCode in the
closed environment, any engine through the gateway with a real provider.

## Two modes, one run

`engines.<key>.mode` is `folder` or `steps` (the fallback, and the only mode
without working folders). The run around the engine is the same in both: start,
the confirmed write (`agentClaimWrite`, once), the draft prepared and committed,
the finish. Only the middle differs: the step loop, or one launch of the
engine's own program.

- In the folder mode the engine's program is started through `sandbox.run` in
  the chat's draft (`/work`), with the project read-only (`/project`) and its
  own folder `/engine/<kind>`. The code that builds the command uses `ctx`
  only, so the same adapter works in the closed environment and without
  isolation.
- An adapter (`src/folder/<kind>.mjs`) knows one program: `launch()` returns
  the command, arguments, the whole environment, stdin and the settings files
  to write into the engine folder; `reader()` turns the program's output into
  common events (`session`, `message`, `tool`, `usage`, `result`, `error`).
  Stop, deadline, the commit and the progress events are not the adapter's.
- The program gets its own `HOME`, `XDG_*`, `APPDATA` inside the engine folder.
  With the machine user's folders it would load that user's settings, MCP
  servers and instructions.
- Settings that carry the addresses of one launch (the MCP URL, the gateway)
  are written in `setup(ctx)` of the launch: the addresses exist only then.
- A key with a profile (`claude-kimi`) is one more engine of the kind with the
  same profile name in the service. A provider with a compatible API is such a
  profile whose key comes through the gateway.

## The engine folder holds the session, not caches

Verified 2026-12-20 (branch `install-fixes`; `codex features list` on 0.145 and 0.179). The chat's engine folder
counts in the project's place and goes into the backups, so it holds what the chat cannot continue without (Codex
`sessions/` and `state_*.sqlite`, Claude `projects/`, OpenCode `data/opencode/`, the session pointer) and nothing a
program rebuilds by itself.

- A program feature that fills the folder with downloads is switched off in the launch's settings: Codex keeps the
  ChatGPT account's plugins and apps (`plugins/cache`, `cache/remote_plugin_catalog`, about 45 MB per chat) unless
  `[features] plugins = false, remote_plugin = false, apps = false`. The executor's engine needs no account
  extensions anyway: CRM and sites come only through the executor's MCP server.
- What a program may still leave is listed once (`ENGINE_CACHES` of `src/folder/index.mjs`, relative to the engine
  folder): the backups exclude it and the archive of a draft drops it. It still counts in the place — it is used.
- No cache folder shared between chats with write access for engines: plugins carry skills and MCP settings the
  program runs, so one project could plant them for another. Read-only sharing breaks the program's own updates.
- One adapter object serves every run of its engine, several at once, so it keeps nothing of a launch in itself. What
  belongs to a launch goes out through `launch()` and comes back: `built.model` → `reader({model})`, `journal({…, model})`
  (runner 1.0.4; a shared «last model» had counted one of two simultaneous runs by the other's price). A new adapter is
  checked with two runs on different models at once (`tests/folder-scenarios.mjs`).
- An adapter may reject a program version it does not speak to (`versionProblem(line)`): `check` reports the engine
  «not ready» with the reason instead of «ready» and a failure at the first run (OpenCode 1.x from npm vs the 2.x the
  adapter is written for).

## Session and usage

- The engine's session id is kept next to the session
  (`engineDir/<kind>/skeeks-session.json`), not only in the chat: the chat's
  binding is written once (`bindEngine` refuses another id), while a program
  may change the id. The next run, a run after a graceful restart and a
  redelivered run resume from the pointer.
- Programs report usage differently: Codex gives the totals of the whole
  session in every `turn.completed`, Claude gives the session's total cost on
  resume, OpenCode gives each step. The adapter marks session totals; the
  executor stores the last totals in the pointer and counts the difference.
- A released run's checkpoint in this mode is `{mode: "folder", session,
  usage, pending}`: the work itself is in the draft and in the engine's
  session, and the engine is told its work was interrupted and its files are
  where it left them.

## Failures and usage of a broken launch

Verified 2026-12-20 (branch `runner-polish`; the test engine on Windows and in WSL, adapters by unit checks, the
Codex session journal format against a real `~/.codex/sessions` file). Not yet seen on the machine with real programs.

- The employee gets one honest sentence: «did not start» only when the environment says `started: false`; a program
  that started and failed — «stopped after N s: exit code / crash by signal / program not found (126, 127)» unless the
  adapter recognises the reason (sign-in, limit). The journal (`engine.failed`) keeps the reason, code, `started`, memory
  peak, the engine's own errors and notes, and the tails of stderr and stdout — through the shared mask of the executor
  (the launch's MCP and gateway tokens and token-like words replaced). Output is never quoted to the employee.
- Usage is counted from the engine's events while it works, so a stop, the deadline, the memory limit or a crash still
  report what the model did (`agentFinish.usage` of the failed run). Claude Code: per model call from
  `assistant.message.usage` (one call may come as several messages with one id — counted once), the final result adds
  only the rest. Codex and OpenCode put a model call into their output only after the call's tools (Codex at
  `turn.completed`, OpenCode in the step's line), so a launch stopped during a long command showed nothing — on the stand
  stopped Codex and OpenCode runs came with zero tokens. After every launch the executor reads the program's own journal
  (`engine.journal` of the adapter) and adds only what the output did not show:
  - Codex — the session journal `sessions/…/rollout-…-<session>.jsonl`: `token_usage_record` (the thread's totals and the
    model) comes right after the model's answer, `token_count` (the same totals) only after its tools — a stop during a
    command leaves the first only (verified 2026-12-21 on a real Codex 0.179). Records of another thread of the session
    (a review helper) are skipped; `output_tokens` already includes reasoning. The session's totals are kept next to the
    session, so the next run counts only its own calls.
  - **The number of model calls of Codex always comes from the journal**, also for a launch that ended normally:
    `turn.completed` carries the totals of a whole turn, and a turn is many calls (one per round of tools), so counting
    output events gave one call per turn (production 21.12.2026: a stopped run with 26 tool calls and one model call).
    A call is a growth of the thread's input totals after the totals at the launch's start (`launchSince`; both records
    of one call carry the same totals); the journal's count tops up what the output counted, never subtracts (verified
    2026-12-22 against real rollout files, one `token_usage_record` per tool round; `tests/folder-scenarios.mjs`, a turn
    of three calls).
  - OpenCode 2 — its session database `data/opencode/opencode.db`: `assistant` and `compaction` rows of `session_message`
    of the session and its subagents created by this launch, with tokens and cost. Only those rows are read (the database
    also holds sign-in tables); `node:sqlite` is needed (Node 22.13+), without it nothing is recovered.
- The model of a program that does not name it (Codex by a subscription: neither the command line nor the output) comes
  from the same journal (`token_usage_record.model`, `turn_context.model`) into `agentFinish.usage.model`; the service then
  needs no `engineModels` for it. A model chosen in the chat stays first.
- The program's own price is its price list: taken only from a program at its own provider at that provider's prices
  (`programCost`, default only for `auth: none`). Through another provider's gateway (Kimi through Claude Code) or by a
  subscription the executor sends no engine cost; the service counts by its model catalog or shows none. A call whose
  cost never came leaves the run without an engine cost.

## Stop paths

One abort signal reaches the launch: stop from the chat, the deadline, a drain
after `drainSeconds`, a lost link, and the engine's own silence (`idleSeconds`
— the run's step timeout does not apply to one long launch). The executor
waits for the launch to end before it commits or releases, so the draft is
quiet. A stopped run commits what the engine did as interrupted; a released or
lost one commits nothing.

## The executor's MCP server

- It runs in the executor, outside the environment; the environment gets one
  more «port → socket» pair (`spec.services`) and the launch's one-time token.
  The employee's REST token and the bridge key stay in the executor.
- Plain JSON over HTTP is enough for Codex, Claude Code and OpenCode: POST
  with JSON-RPC, 202 for notifications, 405 for GET (no server stream), the
  client's protocol version echoed when known. A tool failure is an `isError`
  result, not a broken connection.
- A tool decides nothing: a read is a REST call with the key of its target
  (the CRM or the site checks rights); a write only records the run's pending
  confirmation and tells the engine to finish. A second write in one run is
  refused. The engine's own approval prompts are switched off for these tools
  (Codex: `default_tools_approval_mode = "approve"`, `required = true`;
  Claude: `--allowedTools mcp__<server>`; OpenCode: an allow rule
  `<server>_*`) — otherwise a headless program silently refuses them.
- A tool exists only when the run has its target: `crm_*` and `site_*` are one
  set of code with different keys ([ai-targets.md](ai-targets.md)).
- A refusal of the CRM reaches the engine and the employee as the CRM's reason, never as a bare «HTTP 422» (verified
  2026-12-21, `crmRefusal` of `src/executor/run.mjs`): only the message and the field errors of the answer (`error` or
  `message`, `errors` as «field → messages» or `[{field, message}]`), masked, up to 500 characters. A confirmed write the
  CRM refused (400, 403, 404, 409, 422) changed nothing: the chat's progress shows «CRM не выполнила действие …: <reason>»,
  the engine gets it as the outcome (`outcome.refused`) and may correct the data and propose the write again — a new
  confirmation and a new claim. A lost answer or a 5xx during a write still ends the run asking to check the result.
- `image_generate` is the only way an engine makes a picture: the executor's shared generator
  ([ai-images.md](ai-images.md)) puts the file into the draft.
- `attach_to_answer` copies a draft file into the executor's store and returns
  nothing but its key with the answer; `project_transfer_propose` only records
  a proposal that travels with the answer — the service shows it and checks the
  right when the employee presses the button. Both survive a graceful restart in
  the folder checkpoint (`attachments`, `transfer`).

## Sign-in

- `auth.type: "gateway"` — the program gets the gateway address and the launch
  token; the provider key is never in its environment (a scenario dumps the
  environment and checks it).
- `auth.type: "subscription"` (development only) — the program's sign-in files
  are copied from the engine's sign-in folder into the chat's engine folder and
  back when renewed; they are never read or logged. The engine can read them:
  record that as a residual risk.
- Keys and tokens in an engine's `env` setting are a settings error.
- **A personal subscription is one person's** (verified 2026-12-25, `skeeks-ai-runner` branch `google-engine`,
  `tests/antigravity-scenarios.mjs`). Rights of the service are not enough: `rbac/init` gives every engine to
  administrators. The executor holds the rule: `engines.<key>.ownerUserIds` refuses the runs of other chat owners before
  the program starts, and an engine that needs an owner (`antigravity`) is a settings error without exactly one. A user's
  number is a person only within one service, so it goes with `ownerService` (the main service by default). In the folder
  mode the setting was silently dropped before: a restriction needs a scenario with a foreign owner, not a setting.
  Such an engine (`personal: true` of the adapter) is refused to every audience but an employee, whoever's number a client has.
  An order may name another engine than its chat (`agentStart.engine`, a build): the check is on the engine of the order.
- **In the service such a profile is given by name** (verified 2026-12-25, `cms-ai-service` branch `google-engine`,
  `tests/engine-users-stand.php`): params `cmsAi.engineUsers = ['<profile>' => [<user id>]]`. No permission is made of it, so
  `rbac/init` gives it to nobody and `root` does not get it; the list alone decides, a wrong value closes it. Whatever is common
  (permissions, `client.models`, the studio's builds) takes `AiAccess::commonEngineKeys()`; whatever shows a connection to
  administrators (limits, notifications) asks `AiAccess::seesEngine()`. `engineKeys()` only tells that a profile is set up.
- **The closed environment does not hide a subscription's sign-in from the model.** The program needs the file in its engine
  folder and a command of the model runs as the same user: `cat` read the whole of a fake one (closed environment,
  2026-12-25). Where the model must not reach it, the engine has no shell, no write access to its own folder, no reading of the
  sign-in, and a draft that already holds the program's own hooks, MCP servers or plugins is refused before the launch.
  These rules are kept by the program, not by the environment: prove them on the real program before a real sign-in.
  Commands are given back as the executor's tool (`shell_run`, `src/executor/shell.mjs`, `commands: "apart"` of the adapter):
  each is a launch of its own through `sandbox.run` with the draft and without the engine's folder, the gateway and the
  executor's services, so the sign-in is not hidden there but absent. The folders a program loads code from are closed for
  the command (`spec.closed`), otherwise it would plant there what the program runs beside the sign-in. Verified in the closed
  environment 2026-12-25; without isolation there is no such tool.
  A limit counted per launch becomes a limit per command there: the budget of sending to hosts open for reading is one object for
  all launches of the run (`spec.sent`). Memory stays per launch, so a command and the program may take two limits together.
  The program's `/tmp`, processes and other chats' drafts are checked by a command that looks for them, each check by a breakage
  (`tests/antigravity-scenarios.mjs`, closed environment). Skills need no words of their own: the prompt of such an engine says that
  «выполни команду» and a bash block mean `shell_run`.

## An adapter written before the program was run

Verified 2026-12-25 (`src/folder/antigravity.mjs`, `tests/fake-antigravity.mjs`, then the real `agy` 1.6.4):

- Before any sign-in run the real program in a container without a network against a double of the model (its own API address
  setting, a fake key, a fake sign-in file) with the settings the adapter writes, and let the model ask for everything it must
  not get. It found what the documentation did not say: input tokens told without the cache; an action no rule names
  ends the turn in silence instead of a refusal; tools that run scripts missing from the list of tools; hooks and MCP servers
  of the project folder started though the folder is not trusted, from two more folder names. Repeat it for a new version.
- Then the same inside the executor's own closed environment (`tests/antigravity-scenarios.mjs --agy=<program>`,
  `tests/agy-with-model.mjs`): the engine's command is a small program that starts the double of the model on the loopback of the
  environment and the real program beside it, with the executor, its MCP server and its tools as they are. It found six skills
  the program adds of its own; like those of Codex they are switched off, by name (`skills.json`, `exclude`). Never on a working
  machine: an executor ends every launch of its user when it starts.
- Say in the adapter, its double and README that the format comes from the publisher's documentation, and list what the
  first real launch must confirm. A double repeats the author's reading of the documentation; it proves the executor's
  side, never the program's.
- Totals whose scope the documentation does not tell for a continued session (this launch or the whole conversation) are
  not counted in a continued one: `reader({model, resumed})`; the steps are. An undercount is visible, a double count is
  a wrong charge.
- The suites of a site run through another adapter without a copy of them: the double of the program carries out the test
  engine's orders and tells them in its own format (`approval-bench.mjs`, `--engine=antigravity`). Take the order alone from
  the prompt: the chat's former orders are quoted in it too. The double keeps a session for each conversation id: with one for the
  folder a build in a session of its own is not proved.
- Tools of the executor are given to the model at once where the program would list them lazily (`mcp.tools` of `launch()`);
  otherwise engines are not compared alike.
- A tool is told to the chat at its first event, not at its end: a long command otherwise looks like silence.
- A program's own web tool that no permission rule names is refused by its hook; where a failing hook lets the call
  through, the hook is a single `echo` of the decision, and the double runs it through the shell to prove it.

## Responses API (verified 2026-12-30)

For Codex in the project sandbox, the per-launch gateway sends a signed request for each model call. The shared gateway's `responses` provider accepts POST /responses or /v1/responses. Read terminal response.usage once per call, subtract cached input once and keep reasoning inside output. Do not add CLI totals to these ledger rows. The gateway test tests/codex-responses.mjs uses the real CLI and a synthetic supplier. It does not establish entitlement to use a ChatGPT plan.

For a personal Codex plan the project node uses gateway auth with personalPlan enabled, an owner restriction, a separate local session home and no login files. A signed POST to /models supplies model_catalog_json for the installed CLI. Each /responses call needs a fresh request ID and the same signed personal scope. Only the gateway-side helper talks to the official login manager. One active account directory per profile, shared by every consumer of that login. Renew on demand, coalesce renewals and never replay inference automatically after HTTP 401. Keep secrets out of the profile registry. See gateway tests/codex-plan.mjs and runner tests/codex-plan-real.mjs.

## Official programs on the gateway host (verified 2026-12-30)

With folder auth `remote`, Codex and Antigravity run on the gateway host with an empty read-only local workspace. The original run's MCP dispatcher handles service tools and, by default, project commands via `shell_run`. Never send provider login files, the bridge key or an MCP bearer across this boundary. Tool results can contain file contents. A session on the gateway is separate from the project and has its own lifecycle.

Personal Codex only (null service): `auth.execServer` is a fixed read-only binary on the project node and requires explicit opt-in in both gateway profiles. The runner starts one isolated stdio exec-server per launch without an engine directory. On the gateway, verify that app-server has no local environment and that the project cwd is /work before sending the prompt. Native commands and patches use the run's ordered exec channel, with no shell_run fallback. Resume the same thread and account for the difference from the previous journal totals. See runner docs/subscriptions.md.

The CRM signs the profile, engine, owner and chat together with the existing service and executor. The gateway matches the profile before opening one ledger record per CLI launch. CLI totals include cached input, the ledger stores input minus cached, and CRM adds cached back once. Codex journal recovery and the final event describe the same turn. Take the increase over the prior session totals once. Antigravity reports incremental step usage. Missing figures after interruption do not prove zero consumption. See runner tests/remote-real.mjs and gateway tests/subscriptions.mjs.

## What differs between program versions

Check an adapter against the real program before trusting it
(`tests/real-engine.mjs`): flags, settings formats and output events change.
Seen on 2026-12-20: Codex prefers `config.toml` over `-c`, exec's sandbox
needs `-s` on the command line, own tools come as `tool_call` items; Claude
Code defers MCP tools behind tool search unless `ENABLE_TOOL_SEARCH=false`
and reports the session's cost cumulatively; OpenCode 2 uses
`permissions` as a rule list (last match wins) and `mcp.servers`.
