# SkeekS AI units and the unit account

Verified 2026-12-21, branches `units` (steps У2-1, У2-2 of platform-plan `crm/ai-units.md`), `units-runs` (step
У2-3, runs and the account) and `units-crm` (step У2-4, the CRM side) of `cms-ai-service`.

## The unit and where a run's units are counted

- 1 000 000 units = 1 USD of cost at the official API price. The weight of a token is the model's price in USD per
  million tokens from the model catalog (`params cmsAi.models`: `input`, `cached`, `output`), so there is no second
  table of coefficients. A run on a subscription is counted as the same model through the API.
- `units = ceil(((input − cached) × input_rate + cached × cached_rate + output × output_rate) × factor) + images ×
  perImage + browserCalls × perBrowserCall`. `cached` is a part of `input`, as `cms_ai_run` keeps it. The factor of a
  profile is `params cmsAi.units.factors`, looked up by the profile, then by the engine key, 1 by default.
- Count in integers: rates and the factor as micro-units (six decimals), split whole and fractional parts so nothing
  overflows, round up once per run. Floats give off-by-one units and a recalculation that differs.
- One place: `ChatApi::finish`, the single place a run is closed (executor answer, stop, reconciliation, queue
  refusal, unsaved answer), inside its transaction, after the run is closed, from the tokens already saved on the run
  (`RunBridge::saveUsage` runs in the same transaction before it). It writes `cms_ai_run.units` and `units_basis`.
  The calculation must never throw there: a failure inside the bridge's savepoint turns into a refused answer.
- Special cases are decided by `RunUnits::calculate` only, by what the code can tell apart: no `started` event, or a
  failed/stopped run without tokens, model calls and tool calls — `not_started`, 0; the answer the CRM could not save
  (`RunBridge::ANSWER_UNSAVED`) — `unsaved`, 0; no tokens but the run worked — `time` (units per minute from the
  `started` event, at least a minimum); tokens of a model without a usable catalog row — `unpriced`, units null (never
  a silent zero or another model's price). Everything else is a manual refund.
- Pictures (verified 2026-12-22, branches `units-images` of `skeeks-ai-runner` and `cms-ai-service`): the number of
  pictures of the executor's shared generator ([ai-images.md](ai-images.md)) comes with the run's usage,
  `agentFinish.usage.images`, next to `calls` and `tools`; the generator's tokens are another model's and never enter the
  engine's tokens, so a picture is counted by number (`perImage`, 100 000 by default). **The executor counts** a paid
  generation — a picture the generator returned — never a refusal of the generator, a refused reference or a full queue.
  Order: the generator's answer → the run's marker → the usage → the file in the draft. A crash after the marker counts
  the picture even without its file (paid); an engine that makes it again after a crash is a second paid generation
  (2); only a crash between the generator's answer and the marker loses one (an undercount, never a charge for a picture
  that cannot be proved). The scenarios set the engine's own state after the crash, never wait for an event's timing
  (a check that killed the executor on the «picture ready» event failed once in four: the engine had not yet recorded
  the directive and made the picture again). **Never twice,
  never lost**: the count lives in the run's usage (the release checkpoint `checkpoint.usage`) and in the run's marker
  of the draft (`skeeks-ai-run.json` in the draft's git folder — the executor's, read-only for the engine), which a
  redelivery of the same run after a crash reads; the run takes the larger of the two, never their sum. A repeated answer
  carries the same usage. **The service stores, never adds**: `RunBridge::saveUsage` writes the number into
  `cms_ai_run.images` (an integer clamped to `RunBridge::MAX_IMAGES`, a bad value is 0, the answer is never refused for
  it; no column — not written), `RunUnits::facts` reads it, the debit's journal entry keeps it. An executor without the
  field means 0 pictures.
- Older runs are counted by a console command (`cms-ai-units/recalc`, dry run by default, `--apply`, `--all`); the same
  run always gets the same number.

## The unit account and its journal

- One CRM service (`cms_deal`) — one account (`cms_ai_account`); its term is the service's `end_at`, never copied to
  the account. The journal (`cms_ai_unit_entry`) is only appended; a correction is a new entry.
- Every change of a balance: begin (or join) a transaction, lock the account row `SELECT … FOR UPDATE`, look the key up,
  append the entry with `balance_after`, update the account's balance in the same transaction. The order of locks is
  one for all code: the chat (`ChatApi::lock`), then the account, then the service row (a grant writes its end).
  Verified by four processes debiting overlapping keys at once: without `FOR UPDATE` the check fails.
- Idempotency key `source`, unique per account (a unique index is the backstop, the lookup under the lock is the rule);
  a repeat returns the entry written the first time and changes nothing:

| Entry | Key |
| --- | --- |
| debit of a run | `run:<run>` |
| refund for a run (never more than its debit) | `refund:<run>` |
| grant, top-up, correction from a form | `form:<key issued when the form opens>` |
| burn of a term that is over | `burn:<Y-m-d of the term end>` (one per term) |
| remainder burnt by a renewal before the end | `renew:<key of the grant>` |
| automatic grant by a payment (later) | `bill:<payment event>` |

- The balance may go below zero (a run that started is never cut off); a debt never burns and the next grant pays it
  off by simple addition. A grant after the end of a term first burns that term's positive remainder with the key of
  the scheduled burn, so the two never burn twice. A renewal before the end keeps the remainder by a rule (`cap` —
  no more than the new package, the owner's decision; `carry`; `burn`).
- The burn skips an account while a run of it is working (`cms_ai_run.account_id`); that run is debited from the ending
  term and the next pass burns the rest. A new run after the end is refused by the acceptance check, not by the burn.
- Reconciliation: the sum of the journal equals the balance and the last entry's `balance_after`
  (`cms-ai-units/check`, exit code 1 otherwise).

## Runs and the account (`UnitGate`)

- One switch of the project, `params cmsAi.units.enabled`, off by default. Off means exactly the behaviour before the
  account: no account looked up, no refusal by the balance or the term, no debit, the `account_id` columns not touched
  (the code runs without their migration); units of runs are still counted. A run accepted with accounting on is
  debited when it closes even if the switch went off meanwhile; a run accepted with it off never is.
- The payer: the project's own account (`cms_ai_project.account_id`), else the chat's, else the one bound to the site
  ([ai-projects.md](ai-projects.md), «Who pays»).
- The account belongs to the chat: `cms_ai_chat.account_id` is that account when the chat is created (an
  older chat gets it at its next accepted run), a run copies it into `cms_ai_run.account_id` — confirmations and
  follow-ups too. The debit goes to the run's account, so moving or unbinding a project does not rewrite history;
  existing chats keep spending from their account, a new chat of an unbound project is refused.
- The debit is one call in `ChatApi::finish`, right after `RunUnits::settle`, in its transaction (`UnitGate::debit` →
  `UnitAccount::debit`, key `run:<run>`). Consequences verified on the stand: a repeated answer of a closed run debits
  nothing; an answer the CRM could not save rolls its debit back with the bridge's savepoint, the same answer saved
  later is debited once; three refusals close the run as `unsaved` without an entry; a queued run stopped or a lost
  run that never started writes nothing; a working run stopped or lost by the queue is debited by its tokens. The
  debit must not throw: a run whose account row is gone is logged and closed without a debit.
- Acceptance of a new order sits next to `UsageLimits::ensure` in every place of `ChatApi::send`, in the order
  «repeat of an accepted message → limits → balance»: once before attachments go to the executor (no lock, so a
  refused order sends no bytes) and again inside the transaction that writes the run, under the account row lock
  (after the chat lock). Accepted when the service is active, its `end_at` not passed (the burn is not waited for),
  the model (chosen, else the profile's default) has a rate, and `balance − Σ estimate(engine of each working run of
  the account) > 0`; the estimate is `cmsAi.units.runEstimate` (by profile, then engine, 250 000 by default).
  Refusal: 429, nothing written. A confirmation and a follow-up are never checked.
- **The lock alone is not enough under REPEATABLE READ.** The transaction of `send` reads (ownership, limits) before it
  takes the account lock, so its snapshot predates a run another request commits while this one waits; both pass.
  With accounting on, that transaction runs at READ COMMITTED (`$db->transaction($fn, Transaction::READ_COMMITTED)`,
  ignored when nested). A locking read of the runs instead would deadlock with `finish` (run row, then account).
  Verified by four processes sending at once where the balance covers three: three accepted, one refused; without
  READ COMMITTED all four passed.
- The window learns the refusal in advance from the chat state (`units`: balance, granted, spent in the term, term
  end, `refusal`, `reason`, next to `limitNotice`); `ChatApi::usage` gives the project account's summary.

## The CRM side of the service (`UnitCrm`, `UnitForm`, `UnitMaintenance`)

- The service type «SkeekS AI» is found by its code `skeeks-ai` ([deal-client-access.md](deal-client-access.md), «The code
  of a service type»); by its name only while no type has the code. The account is a deal resource
  (`dealAccess.resourceProviders`, `skeeks_ai_units`) that says it does not move (`DealResource::$isMovable`): the balance
  and the journal belong to the term of this service.
- No rights of the package: an employee acts on the account when the service is his — the administration, the services
  permission `cms/admin-company` and the service in `CmsDeal::find()->forManager()` (`UnitCrm::canManage`), the same as
  the card's own windows. The windows are hidden actions of `AdminCmsDealController`
  ([crm-card-blocks.md](crm-card-blocks.md), «Windows of a package on a core record»).
- A grant writes the end and the activity of the service through the `CmsDeal` model (`save(false, ['end_at',
  'is_active'])`) inside its transaction, after the account and the service row locks: the change is in the service's
  journal (`CmsLogBehavior`) and reaches the subscribers of `CmsDeal` updates (client protection recount, VPS start);
  direct SQL bypassed both. The model's own transaction becomes a savepoint. Every form operation also writes a line into
  the feed of the service (`DealAccess::writeDealLog`).
- **Days are days of the CRM, not of the application.** skeeks.com runs PHP and Yii in UTC while the formatter and
  contracts use Europe/Moscow (`CmsContract::dayTimeZone()`); «the end of the chosen day» by `strtotime('tomorrow')` was
  02:59 of the next day in the CRM. End of day, day texts and parsing of «Y-m-d» go through one zone
  (`UnitAccount::dayZone`, `format`, `parseDay`), never `date()`/`strtotime()`.
- Burn and warnings are one scheduled pass (job `cms-ai.units`, lane `maintenance`, every 15 minutes, registered only when
  the project has `cmsAi.units`). A warning (low balance below the share `warnShare`, 0.2, of granted in the term — the same params as the window; `warnDays` before the
  end) is marked on the account under its lock — once per term, a grant clears both marks, a top-up the low one — and
  the notification (core kinds `cms-ai.units.low`, `cms-ai.units.expiring`, `eventKey` kind:account:term start) goes
  after the mark to the employee of the last grant, else the author of the service. Clients are not notified until the
  core has notifications by service (`UnitMaintenance::notifyClient` is the place).
- The services list cannot tone a whole row by the package (one `rowOptions` of the section): the package column carries
  the tone in its own cell.

  end, `refusal`, `reason`, `warning`, next to `limitNotice`); `ChatApi::usage` gives the project account's summary.

## The section «SkeekS AI» of the services

Verified 2026-12-22, branch `ai-section` of `cms-ai-service`, set `units-section-stand` and the pages on the stand.

- One rule of visibility for the accounts, the journal and the choices of their filters: the services of
  `CmsDeal::find()->forManager()` (`AiUnitAccountQuery::visibleDeals()`), as `IN` subqueries, never joins. Names of projects
  and people in a filter come from the entries the employee sees, not from the whole installation.
- The list has the tones and the order of the other service lists: over or in debt first and red, ending or low yellow,
  switched off pale and last. The tone is one PHP function (`UnitCrm::tone`) and one SQL expression for the order
  (`AiUnitAccountQuery::toneOrder`); the set compares them for every account.
- Records for the standard grids are read-only models (`beforeSave`/`beforeDelete` throw): an append-only journal gets the
  grid, filters and saved views without a second way to write it.
- Rows use the windows of the card: the same action configs, only the record differs (`UnitCrmActions::dealOf()` gives the
  service of an account row).

## The window: units for everybody, tokens for administrators

Verified 2026-12-21, branches `units-window` (step У2-5) of `cms-ai-service` and `cms-ai`, set `units-window-stand` and
the window on the stand with an administrator and an employee without the administrator right.

- Who sees tokens, cache, the price and the model's code of runs is decided by the service only, in one place
  (`ChatApi::showTokens()`): accounting off — everybody, as before; on — only `CmsManager::PERMISSION_ROLE_ADMIN_ACCESS`.
  For the rest the fields are never put into a response (chat state: the figures under an answer and the context;
  `usage`); the window draws what came and hides nothing itself. A new response to the window with tokens goes through
  the same check. Run events carry no tokens, except the line of a
  ready picture: the executor ends it with `; токены генератора: …` (the text model that calls the picture tool, not the
  picture itself), and `ChatApi::stepText()` cuts that tail for those who may not see tokens — in the live progress, the
  opened chat and the finished steps. Change the wording in both packages together.
- Accounting off must leave every response to the window as it was, key for key: new keys (`units` under an answer,
  `unitsEstimated`, `unitsEnabled`, `tokens` in `usage`) appear only with accounting on; the set compares the full key
  lists. The window switches by them (`units` null, no `unitsEnabled`), never by its own guess.
- Without tokens the context is given in shares (percent of the window, parts as shares), not hidden: the size of the
  last call is a token figure. A run without units because its model has no rate is `unitsUnknown`, shown as such, never
  a zero; a run counted by time is `unitsEstimated` («≈»). Model titles of the catalog stay visible to everybody — the
  composer offers them and «Расход» groups by them; the code of the model does not.
- The refusal known in advance is counted for the model the window will send: the chat's model, or the single model of a
  profile that offers no choice (`ModelCatalog::forEngine` with one entry), never the profile's default when the window
  sends another — otherwise the window forbids an order the service would accept. The window blocks sending (message
  and attachments) only on a refusal for the same engine and model it would send; the service still refuses with 429
  and the same text.
- Thresholds of warnings are read in one place — `UnitCrm::warnShare()` / `warnDays()`; `UnitNotice` (the window's line) takes them from there and adds its own condition «the balance is above zero» (a debt shows the refusal instead). Formerly worded as: one class (`UnitNotice`: `cmsAi.units.warnShare` of the granted, `warnDays` before the term
  end); no warning while a refusal stands. Limits `cmsAi.limits` stay in tokens and their block in «Расход» stays.
