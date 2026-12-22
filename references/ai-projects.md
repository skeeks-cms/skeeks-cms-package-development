# Projects of SkeekS AI

Verified 2026-12-22, branches `projects-core` of `cms-ai-service` (`Projects`, `ChatMove`, migration `m261222_200000`),
`skeeks-ai-runner` (`src/executor/workspace/move.mjs`) and `cms-ai`; the window — branches `projects-window` of
`cms-ai-service` (`ChatList`) and `cms-ai`; steps П1 and П2 of platform-plan `crm/ai-projects.md`. The
operations and their answers — README of `cms-ai-service`, «Проекты».

## One number, one key

- A project is a row of `cms_ai_project` with its own `id`. `ai_project_id` is the project's key in every table, in store
  keys (`<project>/<sha256>`), in folders and in the trash. `site_id` only says which installation site the project
  belongs to (chats, limits `cmsAi.limits.project`, the default payer). `cms_ai_chat.project_id` is the former CRM project:
  not read, not written.
- Numbers of new projects start at 1 000 000, far above the sites: the former project of a site kept the site's number, and
  the executor's folders of it lie under that number. Never insert a project with an explicit number.
- Hidden kinds hold chats only: `personal` (chats of one employee without a project; `source_key`
  `personal:<site>:<user>`) and `common` (the former empty project of a site). They answer 404 as projects to everybody,
  have no rules (`ProjectRulesStore::forRun`), and nothing can be transferred to them.
- `source_key` is unique: a repeated creation finds the same project. A key from the window lives in the employee's own
  space (`user:<id>:…`); another package passes `<kind>:<number>` of its record as the second argument of
  `Projects::create`, so a CRM record gets one project whoever clicks first.

## Rights in one place

- `Projects::require($id, VIEW|EDIT|MANAGE)` for a project number, `Projects::ofChat($chat, VIEW|EDIT)` for a chat found by its
  owner. Every entry point calls one of them: controllers, `ChatApi`, `Workspace`, the bridge, the observer (without a
  signed-in user — `chatRefusal`). Site section rights (`cms/admin-tree`) have no part in it.
- Not in the project — 404, the same as no such project; in it without the right — 403; archived or in the trash — 409.
- Being the owner of a chat is not enough for what lies in its project. Somebody removed from the project keeps the
  text of his chats and loses drafts, attachments, new runs and moves (a draft holds the project's files); a run
  going then gets 403 from the bridge and is closed by the observer with the reason.
- The executor takes any project number the service sends: a missed check in the service is a leak. A new operation goes
  into the lists of `tests/projects-stand.php`, which give each one another person's project and chat number.
- Names of projects in reports read by others (`UnitCrm::breakdown`, the unit journal) go through `Projects::labels()`:
  «Проект №N» for a reader outside the project.
- A state change that closes a project (trash) is written under its row lock before the executor is asked; orders read the
  row `LOCK IN SHARE MODE` in their transaction, so none slips in between.

## A chat moves: the executor first, the records after

- `move_project_id` marks a move that has begun; the chat stays in `ai_project_id`, with that project's rights, until the
  executor answered. The executor's operation is repeatable, so no answer means «ask again», never «undo».
  `ChatMove::settle()` runs before a run is accepted, before any draft operation and in the daily reconciliation. A
  migration that must move files only sets the mark.
- One mover at a time (`GET_LOCK`): the «busy» a second request gets must not be taken for a refusal of the first.
- At the executor: the new draft is prepared aside, then a journal, then renames that are safe to repeat — the rule of
  [ai-lifecycle.md](ai-lifecycle.md). Files are copied, not Git history: the former project's history would otherwise be
  readable in the receiving one. Only the draft changes; a name conflict is shown as a change of the draft.
- Test a journal by a crash before every disk step (`tests/move-scenarios.mjs`: the N-th `rename`/`writeFile`/`rm` and all
  after it fail, a new instance opens the same root, the chat must be whole).

## Data of the project in the prompt

The name and description are written by employees and reach the engine as one JSON line with a note that they are data
(`projectContext`): line breaks and control characters are removed, so a heading inside starts no section. Rules and
skills of the project are instructions and stay a separate part. Checking that a word is in the prompt with the test
agent's `#prompthas` proves nothing when the word is in the directive itself: compare prompt lengths.

## Who pays

The payer of the project (`cms_ai_project.account_id`), else the chat's account, else the account bound to the site. The chat's
account is cleared when the chat moves or the payer changes, so the next run takes the new one; a run keeps its own.

## Lists and pages of the window

- `ChatList` is the only source of lists of chats and projects: `Projects::visible()` (one query) and one query of the employee's
  chats, joined in PHP; the number of queries must not depend on their number (`tests/projects-window-stand.php` measures it).
- Where a chat is shown follows from its project: active — under it; archived or in the trash — on the project's page and in the
  search, never among chats without a project; left by the employee — among the latest ones, `closed`, without the project's name;
  being moved — where it is going.
- The window draws only what the answer allows (`canEdit`, `canManage`, `isAdmin`) and never decides; a button without the right
  is not shown, the service refuses anyway. New HTTP operations go into `tests/access-stand.php`.
- A chat not started yet takes its state from `ChatApi::blank($project)`: the payer, the balance and the refusal depend on the
  project, so choosing another one asks the service again. The window always sends the project, `null` included.
- A closed chat shows its reason instead of the message field, but the field stays while a run is going: it holds «stop».
- The list and the page of a project use no CRM data: the same window works without the CRM. Links to CRM records are step П3.
- One composer and one window of files serve the conversation and the page: they are moved, not duplicated. After a focus is lost
  inside an overlay of a modal `<dialog>`, Esc closes the whole window: focus a button that is really shown.
