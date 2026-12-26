# SkeekS AI: writes without a button («Подтверждать за меня») and the way back

Verified 2026-12-23 on branches `ai-approval` of `cms-ai-service` (`Approval`, `RunActions`), `cms-ai`, `skeeks-ai-runner` (`acts.mjs`) and `cms-hosting`
(`QuickSiteRules`, `SiteMarkup`): test doubles, the closed environment in WSL and a real quick site of the stand with the test engine. Real engines — not run.
Targets and keys — [ai-targets.md](ai-targets.md), the store — [ai-storage.md](ai-storage.md), engine folders — [ai-folder-engines.md](ai-folder-engines.md).

## The mode

- Off for an installation until params `cmsAi.siteApproval === true`. It belongs to a chat **and** one site: `Approval::of($chat)` is the only
  answer whether it is in force, never the column itself. Every road that takes the site away or moves the chat clears the mark as well.
- A run keeps the mode it was made in; the chat's mode is read again before every change.
- A run that writes to a public place gets no CRM: no key is issued, not «issued and unused». A key is not the only road — the engine's session, names
  of linked records, the employee's profile, former answers and their files are closed too. Whatever is added to `agentStart` or `get` is checked for it.
- One session file is not enough: the whole engine folder is mounted. The mode has its own (`ENGINE_FOLDERS`); moving, packing, backups and quotas
  go through that list.

## One change

- former state → intention (`agentAct`) → do | ask | no → change → result (`agentActed`). The service decides on every change anew: a stop, the lease,
  the site of the project, the employee's right, the mode, the limit of 300, then the kind's `judge()`.
- `judge()` is a list of what is allowed. A kind without a list, an exception, an unknown decision, tool, field or value — ask. The words of the
  engine are not an argument. It may put arguments right (`patch`), and the confirmed action goes through the same road.
- `do` is given once for a `ref`, one at a time. The lock of the chat is the first statement of the transaction: a read before it makes a REPEATABLE
  READ snapshot, and ten simultaneous intentions got five permissions in a check that read first (one, when locked first).
- Fields of a bridge call never override its own `op`, `id`, `run`, `lease`: a record's `id` among the fields once replaced the chat's.

## A result nobody knows

- Never repeat. Compare fingerprints of the changed fields: equal to the sent — done, to the former — not done, anything else — unknown (somebody else,
  or the site changed the value). A created record is looked for by name among those that were not there before; no clocks are compared.
- «Not done» is believed only after the longest request could have ended (`runs.settleSeconds`).
- What is begun is finished and reported before the end or the release of the run; what stays open is looked up by the next run of the chat.
- Keys of former states live in the service's table, so `StorageSync::liveObjects()` and `ChatMove` must know them.

## The way back («Вернуть как было», step З8-2)

Verified 2026-12-23 on the same branches and `cms-mcp`: `Reverts` of the service, `revert.mjs`, `restore.mjs`, `pages.mjs`, `pictures.mjs` of the
runner; every kind of write there and back on a real quick site of the stand, all fields compared.

- Both modes keep the journal: a confirmed action on the site goes through `agentAct` with its number when `agentStart.journal` is there, and is
  done to the letter — no `patch`. An older executor ignores the mark and uses `agentClaimWrite`; each road refuses what the other has taken.
- One answer is one message of the employee: the order and its confirmations carry `message_id`. The window sends that number only.
- A revert is a run (`cms_ai_run.kind = 'revert'`, contract 4) without engine, CRM, message, units and limits. Every count or report of runs
  filters `kind IS NULL`.
- Put back former values, never a difference: read, write only fields that are as the assistant left them, read again. A lost answer, a second
  press and a restart are then harmless. Several changes of a record are worked out in memory from the last to the first and written once.
- Somebody else's edit of the same field stays and is named; of another field — neither hinders nor is lost. A made page somebody has worked on
  is not taken off.
- A setting of the theme not saved before is taken out (`cms_theme_update` `unset`), not written with a default.
- The core deletes a replaced picture at once (`HasStorageFile`): a former number is not enough, keep the bytes with the former state and send
  them again. `image_ids` come as `{id: id}`: JSON of another language loses the order, it is in `priority` of the files.

## A record being made: nothing is asked (owner's decision of 2026-12-26)

Verified on branches `approve-all` of `cms-hosting`, `cms-ai-service`, `skeeks-ai-runner`, `cms-ai-client`.

- The kind says it of its own record (`TargetKind::describe()['development'] === true`); the service adds who asks: an employee, in «Подтверждать за меня»
  (`Approval::everything`). Both are looked at before every change, never once per run. A client never has it.
- With `$context['development']` the rules answer `do` or `no`. Sort every reason of a question: a choice of a person (`ask`, `must`) becomes `do` with the
  thing named in the title of the journal; what breaks the site or goes round a check (`forbid`) becomes `no` for the assistant. An `ask` that is left is
  taken for `no`: a card must not appear, and a fault of the rules must not open anything.
- A mark is a column, not a guess by the address; old records do not get it. What makes it untrue (an own domain) takes it off in the same transaction and
  is checked when the mark is read as well.
- An action of the program that waits for a button is done by the same function the button calls (`confirm-all.mjs`), never by a second one.
- A default is no choice: only what differs from the offered mode is remembered, or the mode would outlive the reason it was offered for.

## A page after a write

- Remember which pages open before the write, look after it, conclude after two failures. 500 or a fatal error of PHP — the change, if another page
  of the site opens; 502–504, 429, silence — the change only if the rest of the site opens; a redirect, 404, a page broken before — nothing.
- `cms-mcp` refuses a `view_file` the page would not find (`PageTemplates` repeats the search of `TreeController` and the theme); an old value is not
  checked, what cannot be told is not refused.

## Looking for code in texts

- A list of allowed tags and attributes, not of forbidden words. Take every `<` + letter for a tag start wherever it stands and read its attributes by
  the HTML rules from there: whatever state a browser is in, its tag starts at one of these places. Decode entities as a browser does (numeric
  ones without `;`, `&colon;`, `&Tab;`), drop control characters from URLs, unescape CSS.
- Values of attributes are checked decoded: tooltips and popups of a theme insert them as markup, `data-*` opens foreign pages.
- Plain fields (names, search data) are checked as markup, raw and decoded.
- `popover`, `popovertarget`, `popovertargetaction`, `inert` pass with their own values, `@property` with one of a closed list of types: `"<angle>"`
  looks like a tag, so exactly that text inside styles is let through and nothing near it (verified 2026-12-25, branch `site-markup` of cms-hosting).
- A form written by hand asks, whatever address it has: nobody takes it. Only the search of this very site by GET does not. Requests go through the
  site's own form.

## Pitfalls found

- News and goods lie in one table: only the content's `base_role` tells them apart, so the content is read with the record.
