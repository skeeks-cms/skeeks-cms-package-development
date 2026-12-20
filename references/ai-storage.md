# Storage of SkeekS AI working folders

Verified 2026-12-20 against branches `storage` of `skeeks-ai-runner` (`src/executor/workspace/storage.mjs`,
`blobs.mjs`, `src/executor/backup.mjs`) and `cms-ai-service` (`Workspace`, `StorageSync`, `StorageJobHandler`), step
З1в-6. Layout and file operations — [ai-engine.md](ai-engine.md) «Working folders»; engines — [ai-folder-engines.md](ai-folder-engines.md). Deletion, the trash and sites removed — [ai-lifecycle.md](ai-lifecycle.md).

## Who decides what

- The **executor** owns place: it measures a project, enforces quotas, cleans temporary files, archives idle drafts,
  runs `git gc`, makes backups. Its terms are executor settings (`workspaces.quota`, `retention`, `housekeeping`,
  `backup`); its own timer does the housekeeping — no external cron.
- The **service** owns references: only the CRM knows which store object is live (a `cms_ai_attachment` row with a
  `store_key`). The executor never decides by itself that an attachment is dead; the service never deletes bytes.
- A term that depends on a record (a screenshot's expiry) travels as data: the executor sets `expiresAt` from its
  setting in `agentFinish.attachments`, the service keeps it and drops the key after it.

## Store cleanup is two-pass

`POST /store/{project}/sweep {keep: [sha256…]}` — the full list of live objects of the project. An unlisted object is
only **marked**; it is removed by a later sweep that still does not list it, at least `storeGraceHours` (24) after the
mark, and only if it was not stored again since (a put of the same bytes refreshes the object's time under the lock
the sweep shares). One wrong or empty list removes nothing; an attachment stored right before its row is written is
safe for at least a day. Do not add a one-pass delete «for speed».

## Quotas and refusals

- Everything of a project counts: repository, `current/`, drafts with their git and engine folders, store, archive.
  A draft may hold the project's files plus `draftMb`, never above what is left of the project quota; that limit is
  passed to the launch environment (`limits.diskMb` of the folder descriptor), which stops the engine.
- A refusal is HTTP **507** `{error, reason: quota|disk, scope, used, quota}` whose text says what is full and what to
  do. Callers show it as is: the window (upload), the chat composer (attachment), the run's answer (refused before the
  start or stopped), a tool error to the engine (`attach_to_answer`). Deletes are never refused; transfers are not
  limited (the draft is already counted).
- The machine's disk above `diskFullPercent`: `POST /runs` answers 507 `reason: disk`; the service closes the run with
  a clear text and does not retry. Running runs are not interrupted.

## Changes outside a run survive a crash

Housekeeping, archive and gc never wait for a run: a busy chat (its gate) is skipped, everything runs under the same
in-process locks as runs and file operations (`p<project>`, `c<chat>`, `s<project>` for the store). The order makes
every point safe to interrupt: an archive becomes the chat's draft only when its `state.json` is written (last), and
stays the draft until the restore has rebuilt the folder (its `state.json` is removed first after that); an archive
without `state.json` is an unfinished packing and is removed. Any use of a draft restores it first. Links an agent
left in a draft are removed before the draft is deleted.

## Daily reconciliation in the service

A cms-job type (`cms-ai.storage`) on the `maintenance` lane with a `cmsAgent::$jobs` daily system schedule, one per
installation (`resourceKey`, `overlapPolicy: skip`); the domain service `StorageSync` does the work so tests call it
directly. Per project: full list → pointer; live keys → sweep; usage → `cms_ai_workspace`. Pointer writes take the
row lock of `cms_ai_workspace` (`SELECT … FOR UPDATE`) in both `reconcile` and `applyChanges`; a list is not applied
when the row's `main` changed after the list was asked (pass the row read before the request). Differences go to the
job journal as warnings with paths. An unreachable executor stops the pass before any cleanup.

## Backups

`skeeks-ai-executor backup | backup-check [--restore-test]` with restic. Secrets only in files: the password as
`RESTIC_PASSWORD_FILE`, storage keys as an env file passed to restic's environment; never on the command line, in the
journal or the output — nor the repository address. Exclude patterns are relative (`<root name>/projects/*/current`)
so they match on Linux and Windows. `current/` is not backed up (it is `main`), nor are the caches engine programs rebuild by themselves
([ai-folder-engines.md](ai-folder-engines.md), «The engine folder holds the session»); the restore relies on the executor's
crash repair (locks, `current/` from `main`) and on the reconciliation. The check restores every `repo.git` of the
last snapshot and runs `git fsck`. Verified with a test double of restic and with restic 0.16.4 on the execution machine; the hourly timer is a pair
of units installed with the executor ([ai-installation.md](ai-installation.md)).
