# SkeekS AI units and the unit account

Verified 2026-12-21, branch `units` of `cms-ai-service` (steps У2-1, У2-2 of platform-plan `crm/ai-units.md`). The
account is not wired to runs yet: nothing is debited or refused by it until step У2-3.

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
- The burn skips an account while a run of its projects is working; that run is debited from the ending term and the
  next pass burns the rest. A new run after the end is refused by the acceptance check (step У2-3), not by the burn.
- Reconciliation: the sum of the journal equals the balance and the last entry's `balance_after`
  (`cms-ai-units/check`, exit code 1 otherwise).
