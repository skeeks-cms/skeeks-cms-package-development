# A package that extends SkeekS AI

Verified 2026-12-28, released as `cms-ai-service` 1.32.0, `cms-ai` 1.11.0, `cms-skeeks-site` 1.0.0: `cms-ai-service` (`Extension`, `RunWork`; `tests/extension-stand.php`), `cms-ai` (`PanelController`, `CardBlock`,
`PanelBootstrap`), and the first package made this way, `cms-skeeks-site` (closed, on skeeks.com only). Methods and params — README of `cms-ai-service`, «Расширения».

## The border

- A site of a client gets `cms-ai-client` only (the owner, 2026-12-28). `cms-ai-service` (accounts, units, chats, runs) and `cms-ai` (the window of an employee) are the
  service and live on skeeks.com; selling units is what the service is for and stays in it. Another product of the studio, with its price, name and tables, is a package of
  its own that depends on them, never the other way round.
- The package names its class in `cmsAiExtensions.kinds` of its config, as with kinds of sites (`cmsAiTargets.kinds`) and links. The common code asks all of them
  (`Extension::any`, `first`, `merged`) and never knows who has answered.
- A place that is missing is added as a method with a neutral answer, not as a condition on somebody's data. Both sides are checked: `extension-stand` without
  extensions and with a test one, and the suites of the common package with the other package absent from the config, on a database without its tables.
- Suites of the common package start with `cmsAiExtensions = []` where the result depends on it: a stand has the other packages installed, and a suite that passes only
  beside them hides a dependency.
- What has an owner already goes to him, not through `Extension`: blocks of cards (`CrmCardBlocksWidget::EVENT_BLOCKS`), jobs, notifications, `communication.sendables`,
  words of the consent screen (`oauth2Server.ownApps`), a controller kept at its former address (`modules.<id>.controllerMap`).

## Who pays

- `RunWork` is the only way a run is paid by somebody else, waits for a place, runs on another engine or longer. The answers are taken in the transaction that accepts the run, under
  the lock of the chat, then of the account; `settle()` may give the cost back to the person before the debit.
- Before such code is moved or changed, write the table «case → account, engine, time limit, units taken» on the old version and compare it line by line after: talk, order,
  repeat of the key, second press, refusal, failure, limit of the model, stop, steps asked for, second site, two at once. One script for both versions, everything
  rolled back, no numbers of records in the output.

## Moving a part of a package into another one

- Names in data stay: tables, migrations, job types, kinds of notifications and sendables, addresses, numbers of applications, marks of sources. Class names must not be in data:
  look through every text column for them before the move (jobs here keep a type and an envelope of `cms-job`, not a handler).
- Migrations move as they are, under the same class names: see [package-migrations.md](package-migrations.md), «A migration moved to another package».
- Check a run begun by the old code and finished by the new one, and the other way round for the rollback; a job queued by the old code; the schedule stays one row.
