# Life cycle of SkeekS AI working folders

Verified 2026-12-20 against branches `lifecycle` of `skeeks-ai-runner` (`src/executor/workspace/lifecycle.mjs`,
`storage.mjs`, `store.mjs`), `cms-ai-service` (`Workspace`, `ChatApi`, `StorageSync`, `console/FilesController`,
migrations `m261220_200000`, `m261220_210000`) and `cms-ai` (`PanelController`, `chat.js`), step З1в-7. Storage and
quotas — [ai-storage.md](ai-storage.md); the folder layout — [ai-engine.md](ai-engine.md) «Working folders».

## Nothing is removed for good by a request

- The CRM can only **move** things into the executor's trash: a deleted chat's draft and archive go to
  `trash/chats/<project>-<chat>-<ms>` (`retention.deletedChatDays`, 7), a project to `trash/projects/<project>-<ms>`
  (`retention.trashDays`, 30). The final removal is the executor's own housekeeping after the term. There is no
  «delete for good now» endpoint; do not add one. A wrong CRM (a stand copy, a lost row) costs at most a restore.
- The service never removes bytes: attachments of a deleted chat go by the two-pass store cleanup when their keys
  are no longer listed; a project's files by the executor's term. The service only writes records
  (`cms_ai_workspace_trash`: `trashed` → `restored`/`purged`), and learns `purged` from the executor's `GET /trash`.

## Journal first, every move repeatable

A trash entry's `state.json` (`trashing` / `trashed` / `restoring`) is written **before** the first move; each move is
«rename if the source exists and the target does not». The executor settles an unfinished `trashing`/`restoring`
forward at start (before serving) and in its housekeeping, so a crash never leaves half a project. A trash folder
without `state.json` holds nothing (older than an hour — removed). A removal renames to `trash/.purge-…` first.
Store merges on restore are by content (same key = same bytes); the store's sweep marks start over.

## The project number is free while in the trash

Trashing moves `projects/<p>`, `archive/<p>` and `store/<p>` aside, so the next listing or run opens a new empty
project. Chats that had a draft get `removed: <trash id>` in their mapping (`chats/<chat>.json`): every draft
operation and every run of them answers **410** `reason: removed`. A restore is allowed only while the place is
pristine (no drafts, no archived drafts, `main` with only its first commit); an empty project opened meanwhile gives
its place back; anything else is 409 with what to do. Busy chats (a run holds a draft) refuse both trash and chat
deletion with 409.

## The CRM side

- Deleting the project's files and restoring them is the right of the **administrator**
  and of the project's author (`Projects::MANAGE`, [ai-projects.md](ai-projects.md)), checked by `Workspace`, plus the project's name typed for the deletion; a run of any
  chat of the project refuses it before the executor is asked.
- A chat whose draft went with the trash is «without files»: `cms_ai_chat.workspace_state = removed`; the history
  stays (owner decision 6b), `ChatApi::send`/`confirm` refuse with the reason and the restore date, the window shows the
  same text instead of the draft. A restore sets them back to `active`.
- Chat deletion: records first, then `DELETE /workspaces/{p}/chats/{c}` only if a run of the chat reached the
  executor; an unreachable executor does not keep the chat — the daily reconciliation gives back drafts of chats that
  are not in the database (the executor keeps them for its term anyway).
- A deleted site (`cms_site` row missing) is found by the daily reconciliation, not by site events: its project goes
  to the trash with reason `site_deleted`; a site that exists again within the term gets its files back. A disabled
  site (`is_active = 0`) keeps its files and is reconciled like an active one: it may stay disabled longer than the
  trash term, and the trash ends in a final removal (owner decision 20.12.2026, `StorageSync::siteState`). The reason
  `site_disabled` is only read: an entry trashed with it earlier comes back at the next pass. A deleted site's chats and records are removed `StorageSync::DELETED_SITE_DAYS` (30) after it was
  found and only when nothing of it is left in the trash (owner decision 6a).
- The reconciliation covers every project with a workspace record, a chat or a trash entry (a project with attachments
  only is swept too), but opens no folder for a project that has none (`parts.repo` of the usage is 0 and no record).

## Moving data out of the database

A move of stored bytes to another owner is a console command, not a migration: a dry run by default (`--apply` to
change), repeatable (a moved row is marked: a store key, a journal record `moved`), every moved item read back and
compared by fingerprint. The migration that drops the old columns and tables refuses while anything is not moved, and
its down returns the structure without data. Keep a dump of the old tables outside repositories before the drop.

## The draft archive drops what Git does not keep

Files ignored by the project's `.gitignore` (`node_modules`, `dist`, `.cache`, logs) are not packed: they are build
output. What was dropped is written to the archive's `state.json` (`dropped`) and the first run after the return
gets a progress event naming those folders, so the employee knows to rebuild.
