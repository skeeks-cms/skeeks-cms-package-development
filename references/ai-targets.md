# SkeekS AI: keys and targets of a run

Verified 2026-12-22 on `cms-ai-service`, `cms-ai` and `skeeks-ai-runner`, branches `site-targets`, with test doubles of a site and its
platform (`tests/targets-stand.php`, `tests/access-stand.php`; runner `tests/site-scenarios.mjs`), and the same day on a real
quick site of the stand (branches `ai-quick-sites`, `cms-hosting` `ai\QuickSiteTarget`, `tests/quick-sites-ai-stand.php`). Projects, links and rights —
[ai-projects.md](ai-projects.md); runs and the bridge — [ai-engine.md](ai-engine.md).

## Separate keys

- One run carries a **link key** (the bridge, this run and chat, the current lease) and one key per **target**: `crm` — the employee's REST
  token, `site` — content of one site. Never reuse one for another door: the executor refuses a delivery with equal keys.
- The link key is not an OAuth token: `cms_ai_run.link_hash` holds its sha256, a new one for every delivery. REST and MCP of the CRM
  answer 401. The CRM token does not open the bridge. An operation of the bridge that reads the CRM takes the run's own token
  (`RunCredentials::accessToken($run)`).
- The list of targets may be empty: folder, attachments and pictures only. `cms_ai_run.credential` NULL means «without the CRM»; one that
  cannot be read is a lost run.
- `POST /runs` contract 2 carries `targets`; the runner still takes contract 1. An older runner refuses 2 with a clear text, so the runner
  is updated first. A change of meaning gets a new version number, never a silent field.
- In the runner keys live in `Run`; requests go through `run.call(target, …)`, and every text for the engine, the service or the journal
  through `run.hide()`: a site can send the request back.

## A kind of target from another package

- `params cmsAiTargets.kinds` (code => class) in the web **and** console config, class extends `TargetKind`: `describe`, `issue`, `revoke`.
  The service knows nothing of hosting. A link gives no access, a target does.
- `describe($id, $user)` uses local data only and an explicit employee: the worker has no signed-in user, so no `Yii::$app->user`,
  no `forManager()` without an identity. Null covers «none» and «no right» alike. `address` is the technical origin on the platform's
  domain; the public `url` may be the client's own domain.
- `issue(…, $ref)` stores `$ref` with the key (the label of `site:key-issue`), `revoke($id, $ref)` withdraws by it. `TargetClosed` only when
  surely nothing was issued. Any other exception means «not known»: the service withdraws by `$ref` and asks with a new one.
- One working project of a record: `Projects::create(['target' => 'quick_site:5'])` returns the existing one, so no source key is needed. A
  project in the trash frees the record.

- Rights by number must be the package's own rule, not a copy: give its `canAct()` an employee number and pass it to **every**
  nested call. An extra argument to a method that does not take it is dropped by PHP without a word, and the signed-in user's
  right is used instead. Check a kind three ways: each employee signed in, all of them while an administrator is signed in, and
  in a console process.
- `forManager($user)` still needs `Yii::$app->user` in the console: `User::getSubordinates()` reads its `identityClass`. Fill
  the relation first: `$user->populateRelation('subordinates', …CmsDepartment::subordinateIds($id)…)`.
- A client's service asks `describeFor($id, $deal)` instead: the same client, no right of an employee ([ai-clients.md](ai-clients.md)). Without it the kind is closed to clients.
- The number is the record people have a card of, not a helper row, and lives as long as the thing itself.
- `exists()`, `offered()`, `search()`, `links()`, `numberOf()` serve cards and the choice. A package that makes a record calls
  `ProjectTargets::create($record)` after its own transaction and swallows any failure into the log; after deletion —
  `release($record)`. The daily `sweep()` finds the missed ones.
- A kind registered by a package yields when the installation has set its code in params: two packages with one leaf key
  break the merged config.
- Name the class in params, never touch it when the service is absent; `composer.json`: `suggest` and `conflict` with older ones.
- An external command within a minute, repeated once, has four waits (connection and answer, twice): limit each by a quarter.
- A label finds all keys of a repeated issue. Mask keys in the text of an unreadable answer: its tail goes into errors.
- Skill of a kind: `cms-ai-service` `knowledge/targets/<code>/SKILL.md`, only for runs holding a key of such a site; every line
  checked on a real site.

## The key's life

- Asked for in the job at delivery, not when a message is sent, and not in a web request or a transaction. The row is written first.
  A repeat takes the same key while enough time is left.
- `ChatApi::finish()` only marks the keys; job `cms-ai.target-keys` asks the site, requeueing itself until an answer or the key's end.
  The daily reconciliation finds lost ones. A key whose answer was lost is withdrawn twice, the second time after three minutes.
- A slow external call and the next network step do not share one pass of a job: past a threshold the job requeues itself and goes on
  with what is saved.

## Writes

- A pending write remembers its target (record, address). The same check runs at the button, at delivery and in `agentClaimWrite`;
  any difference is a refusal, never a write elsewhere. A migration down drops such pending writes: older code would send them to the CRM.
- `site_publish` proposes stored bytes, attached to the answer; the confirmed run sends exactly those.
- Links to a site are built by the service from the path the executor reports. The window makes live links only for the CRM's own origin and
  the project's site.

## The check of a site by a program (verified 2026-12-24, branch `site-skills` of skeeks-ai-runner)

- `site_check` answers with words, not pictures: page, trouble, how to correct it. Not every model sees the pictures of tools, so what must be
  right on a page is a rule of the program (`site-rules.mjs`), not a sentence of a skill.
- A run that has changed pages is checked by the executor itself after the engine's answer; the line «Проверка сайта: …» is the program's.
  New errors give the engine one more turn, once a run; remarks and former errors never do. Whatever doubts a rule leaves makes it a remark:
  an error costs a turn of the model.
- Former errors are told by the page as it was: its HTML is kept before the first change and opened only when there are errors at all. The
  `id` of a finding names the trouble, not its place, so it survives an edit of the text around it.
- A site gives a phone its own header by the browser's name: ask for the page of a phone as a phone, both the HTML and the window.
- Checks and looks share one line on the machine and Chromium has a limit of memory, measured on Linux only.

## Skills of a kind and their files (verified 2026-12-25, branches `site-skills` of cms-ai-service and `site-skill-files` of skeeks-ai-runner)

- The text about the kind itself lies in `cms-ai-service/knowledge/targets/<kind>/`; the skills a site is made with — in the package of that work (`cms-skeeks-site/knowledge`, given by `RunWork` as a mode of `Skills`). One text serves an employee and a client: a line that begins with
  `[сотруднику] ` or `[клиенту] ` is for one of them. Never a second copy of the text.
- A skill may have `files/`: only their names go with the run, a text is asked for by its name (`agentSkillFile`) and with `save_to` goes
  straight into the draft. An older executor or service works with the text of the skill alone, so the text must make sense without files.
- A sample is a structure on the variables of `base.css`, with `{{…}}` where real data goes, never an invented price, phone or review. It has no
  scripts and no foreign addresses, no class names of the theme (`row`, `lead`, `card`: Bootstrap changes them), motion only under
  `prefers-reduced-motion: no-preference`, scroll effects inside `@supports`. `tests/skills.php` checks every one.
- An engine given a long list of samples reads none and writes its own page. So the list describes a few variants of a block and names the
  rest (`Skills::SHOWN`), and the skill starts from a draft put together by one call: `skill_read` with `files` and `save_to`.
- A first screen moves by itself when it is opened; motion bound only to the scroll is not seen. `tests/skills.php` requires it.
- Looks are judged by a program only as remarks («вид: …») and only on pages of the kit (`.pg`); a phone menu is counted by full addresses,
  anchors included.
- Pages of the samples are put together by a program (`site_compose`, compose.mjs and site-compose.mjs of skeeks-ai-runner), the model gives
  data only: given markup, it smooths a strong sample down to an ordinary one. A sample tells of its fields in its own marks
  (`{{title!48: hint}}`, `<!--* rows 3-6 -->`, `<!--? note -->`), never in a second file.
- Everything of the data is text, square and curly brackets too (`[sx]…[/sx]` is run by the site). Wrong data is refused in words; nothing is
  cut in silence and no half of a block is written.
- What was made is told by the page itself (`<!-- sx:<block> <print> {data} -->`), so a later chat goes on from there. The print does not match —
  corrected by hand, it stays until named in `replace`. Data read from the site is somebody's text: parsed strictly, with a limit.
- A write of many steps goes through `act()` one by one and passes over what is already so: the same call again is how it is continued.
- The factory template of quick sites is changed by `template:tidy` of cms-quick-sites, never by a migration: a migration goes to all sites.

## The brief of a site (verified 2026-12-25 on a stand with a test engine, branches `site-brief`)

- What a site is made by is data of the project (`SiteBrief` of cms-skeeks-site, as all classes `Site*` below), not a text of the chat. A field keeps whose word it is: `said` > `seen` > `chosen`; a weaker
  one never replaces a stronger. What is needed, asked and never asked comes from the kind of site (`SiteKinds`), the same data for questions, the card and the check.
- «The person has said it» is told by the executor, by sense: phones, hours, dates and prices also in words. A false refusal costs a question, so there are two ways round, both
  leave a note on the card: his very words (`quote`) and the named picture (`file`). A picture in the chat vouches for nothing by itself.
- A site that tells of a person: his file is not his word that everybody may read it. A phone, mail, home address only the file has need his words in the chat; a date of
  birth and numbers of documents are looked for on the pages as well.
- What the person has said is never judged as a factory value or an example, whatever it looks like: a rule that did so made the engine take away her only contact. A check that
  can make the engine remove something must also check that it is there: contacts of the brief and the main action are errors when absent.
- An example in a skill is copied, not understood: «a line of years for an architect» came out on the first real site. Show how to test an idea and say that the examples are not to be taken.
- Pictures of a site are ordered by the engine at once and before the layout, and made by the program: the manner (a seventh axis of `SiteLook`), the palette and what must never be in a
  picture are added to every request by the executor, the engine gives the place and the subject from the words of the person. People, papers, rooms, his works and goods are refused.
  A page names a picture by a word (`picture:hero`); the write waits for it and puts the address, the size, the loading and the frame. A generator that cannot work never stops a
  build: `SiteBrief::pictures` turns from `made` to `drawn` (`svg.drawing` by code), told by `agentBrief.plain`.
- To be to the point comes before being unlike the neighbours: `SiteLook::subject` (by the words of the brief) leaves only the colours and manners of the thing, the mood chooses among
  them, the distance from the last sites only inside what is left; a repeat is better than a stranger. A new subject needs its regex, palettes, manners and lines in `tests/site-look.php`.
  What the person has named himself (tone, hue, manner) is stronger. A look already chosen is good by either rule, the new or the former: a change of rules never repaints a made site.
- Words of a page as a whole (`text-rules.mjs` of the executor): a stub in place of a photo is an error for every site; repeats are a remark and only while a site is being made.
- What the engine writes of the person beyond his words is judged by stems beside the chat and the files, never beside the lists of the brief: they may hold the engine's own words. Only a
  promise is an error; the rest is told to the engine once and to the person at the end: a program cannot tell a paraphrase from an invention.
- One button at a time: a second action waits in `args.then` of the first, and the program run of the first proposes it in its `agentFinish.pending`.
- In a stored look no key of an axis means «chosen before it existed», `null` means «not needed»: only the second may turn into something by itself. An executor names its level in
  `agentStart.brief` (2 — makes and checks pictures) and sends `pictures` with changes of the brief; an older one is told nothing. A new axis follows the same order.
- What the person has told of his thing alone is data too: `SiteBrief::scenes` gives each fact an id made of its words, a section of the page names it (`data-scene`), the check looks for all of
  them. Words of the chat that are not in the brief are told to the engine once before the look is chosen. A check of «is it there» needs a mark on the page, not a guess by the text.
- A build of a site is a run with an engine, a model and a session of its own: the run carries them (`agentStart.engine`), the chat keeps its choice, the brief is the only thing passed over.
  A strong model that cannot work now delays the build and takes no try (`SiteBuild::delay`): never a weaker one in silence.
- One value on many records is one confirmation: the program finds the places from the value of the brief (never from the words of the model), shows them, and writes each as a `part` of the confirmed action with `expect` — the fingerprint of what was shown.
  All parts carry one message, so one press takes them back.
- One series of pictures has one colour mode, said first in every request; the palette is named as the colours of the site, never as an order for the picture. Typography of numbers is put by the executor on the way to the site (`typeset.mjs`), not asked of the model.
- What moves is measured by frames held at a share of the time (`hold` of page-probe.mjs), not by a rule in the styles: a change from one dark tone to another is a rule and no motion.
- Built-in skills and tools of an engine that argue with those of the executor are switched off in its config (Codex: `image_generation = false`, `[skills.bundled] enabled = false`).
- Work paid by the studio (`SiteBuild`) is told from other work by the service when the run is accepted and by facts when it closes, never by a word of the engine: a build is the run of a
  button with a fixed order, what the person adds during it waits for a run of his own, `cms_ai_run.free` and the account of the studio stand on the run. The executor only narrows it
  (`agentStart.free`). A right given once is a row with unique keys for the site and for its owner, written under the lock of the studio's account;
  an unfinished build, stopped by the person too, is a try of it, and one more is allowed by an employee from the card of the service (`SiteBuild::allow`: the row and the journal of the service).
- What the engine writes as SVG passes a list of what is allowed, never of what is forbidden, before the write (`drawing.mjs` of the runner, `drawingRefusal`): tags, `href` and `url()` to
  its own parts only, entities and CSS escapes decoded first. `SiteMarkup` of cms-hosting still lets `url(https://…)` through in a style: do not rely on it alone.
- The size of a drawing is measured by touched cells (24 px from the corner, 1440x900), not by paint: a large line has 1–2 % of paint and 11 % of cells. A drawing is blamed for pushing
  something off the screen of a phone only when without it that thing would be there.
- From a stranger's page only values of closed lists are taken: there is no place in the brief for its words or orders.
- Variety is chosen by the program, not asked of the model: six axes compared with the last sites of the installation. The last looks are one row read
  `FOR UPDATE` — bridge operations run inside a transaction, and a named lock would be let go before the commit. Make such a row with `INSERT … ON DUPLICATE KEY UPDATE`, not `INSERT IGNORE`: the latter shares the
  row, and two that share it deadlock at `FOR UPDATE`.
- A section of a quick site taken off (`publish: false`) still answers 200 by its address and stays in the sitemap; with `redirect_tree_id` it answers 301 and leaves the map
  (stand, 2026-12-25). Whether something is gone is asked of the address itself, never told from the answer of the API.
- A mode given for one run is a mark with the number of that run, valid while the run is active: nothing has to be switched back after a crash.
- A question that waits for a button ends the work of the engine. Whatever is proposed at the end (`site_sections_off`) is remembered and proposed after the check, or
  the check could not give its one correction.
- A confirmed action done without the model must be told to `RunUnits`: a run without tokens is otherwise counted by time.
- Rules of the look are for pages made by the brief (`.pg`); contacts, hours and empty labels are compared on every page of the menu, but not on sections about to leave.

## A site made in passes (verified 2026-12-26 with a test engine and test doubles, branches `site-passes`; the style and the plan by questions — branches `plan-visitor`)

Off until the installation says `params cmsAi.sitePasses` (cms-ai-service, `SitePasses`); the order of the passes and every table of rules are in the README of skeeks-ai-runner, «Сборка в заходах». What other work must respect:

- **The program keeps the order, the engine only works.** A pass is a launch of the engine inside one run (one payment, one try, one «Вернуть как было»); it is over when the executor has seen it on the site itself, never when the engine says so. One return per pass, then an honest line.
- **Whoever judges is not whoever made it**: a session of its own in an empty folder, pictures and the person's words only, no mark to give, findings with a picture and a place. «Better» is a blind choice between two letters drawn at random. Never tell it who made the site or which one is newer.
- **The milestone is `made`**, told by the executor in the middle of the run. After it a stop, a spent limit or a crash of the engine leave a finished site and no failed build; code that reads `state === 'made'` must not take the run for over (`brief.working` is still true).
- **The best state goes back through the journal** (`act()`), so the way back of the whole answer is not broken. After a stop the service lets through only that: `agentAct.closing`, `SitePasses::closing` — an update of a record this very run has written, of a site already made. A new writing tool of a site must report its fields through `finished()` or its changes cannot be put back.
- **State of a long run is written as it goes** (`skeeks-build.json` beside the session pointer): the checkpoint of `agentRelease` exists only for a graceful restart. The site, the journal of the service and our own file are three places, and a crash may fall between any two of them: the fingerprint of what is about to be written is on the disk **before** the write goes out, and a value is ours when it is what we wrote or what we meant. Saving only after the write is a race that a loaded machine wins. Checks cut the executor at the exact moment (`cutAct`, `cutActed` of the bench), never after a pause.
- **A long run holds a place**: one build at a time (`SitePasses::place` in the queue, `run.builds()` at the executor for an order of a chat), edits keep the other places. A new kind of long work needs the same.
- **Lines of the skills** for this way begin with «[в заходах] », those of one go with «[в один заход] »; marks may stand together. The way does not depend on the set of skills.
- **What everybody knows is allowed, and apart**: a section marked `data-common` that the plan has as such; anything there that speaks for the person, gives a quantity (a price, a size, a term, a share) or promises is an error, counting and common names («три шага», «лист А4») are not, a number the program cannot judge is a remark; and he is always told which sections are not from his words. Do not widen the rule to sentences outside such a section: a paraphrase, an invention and common knowledge look the same to a program.
- **How strong** (`SiteLevel`) is the employee's choice and goes to the executor as data (`brief.passes`, `brief.unbounded`); limits for clients and for the studio are told apart there and nowhere else. A pause between passes ends the run: waiting for a person never holds a place of the machine.
- **«Хватит» is not a stop**: `enough` comes with the answer to any event or heartbeat of a site already `made`, the unfinished round is taken back, the run ends as an ordinary success. A round nobody has compared never stays.
- **Before a build the employee sees its model and level.** An order in the chat runs on the model of the chat; the card has a stronger one — the build is not begun until he presses the button or insists (`site_brief.here`).
- **Actions behind a button stand in `s.pending`, the next ones in `args.then`.** Where nothing is asked (`s.confirmAll`) the same queue is carried out at once, so put there only what is right without a person's word: sections of common knowledge are allowed by the owner and are only named.
- **The one question of a build is the style of the pictures, and only when the employee has asked for it** (`level.style = ask`, `brief.passes.style`; the owner, 26.12.2026). By default a site in development is made without a question, `confirmAll` stays what it was. Three hands for the pictures come from the plan, the executor draws the first picture in each, the run ends (`paused: style`) and the machine is free. Do not add a second question of this kind: whatever else is unknown goes to `agentBrief.questions`, which nobody waits for.
- **A choice shown is answered in one press**: `SiteBrief::save(…, 'style', …)` keeps the answer under the revision of the card and starts the run. The answer names the round of the pictures it was given to; the executor writes it into its own state before the service forgets it. Pictures are on the disk one by one, so a restart, a stop or a second press draws nothing again; those not chosen are never sent to the site.
- **The brief is of the project, a build is of one chat.** Its session, state and draft lie there; anything on the card that belongs to the build must say which chat it is (`styles.chat`, `styleIn`), or the neighbour chat begins the build anew.
- **The hand of the pictures is data of the site** (`art`: technique, texture, light, palette, tradition, what to avoid, why): the program puts it into every request, the service keeps it with the brief for later orders. A manner named by the person stands above it; a ready manner of the look is only the spare one.
- **A plan answers the questions of a visitor** in the order he decides (`visitor`), each closed by a section, a question to the owner or a reasoned nothing; a section that answers none is returned. The program never asks for a number of sections: a resume of three is right.
- **Questions during a build** come as `agentBrief.questions`, the answer as `SiteBrief::save(…, 'answers', …)`: the same operation of the window, so neither `cms-ai` nor the client's API has a new one. It is the only text of the person that gets into a build the studio pays for, once.

## Scripts of a page (verified 2026-12-26 on a stand in Chrome, Firefox and WebKit, branches `site-scripts` of cms-quick-sites, cms-hosting, skeeks-ai-runner and cms-ai-service)

- A script written by a model runs on the origin of the panel, so the border is the **browser's**, set by the platform: a page keeps an inert mark (`<script type="text/sx-page" src integrity>`)
  and only `PageScripts` of cms-quick-sites turns it into a script, together with CSP and COOP. An older platform shows the page without it. A page without a mark gets no new header.
- `'self'` in CSP is not a border inside one origin: allow paths (`/form2/backend/`), never the origin or a path ending in «/» at the root. CSP of one page does not hold a script that can reach another
  window of the site: without `Cross-Origin-Opener-Policy: same-origin` it opens `/robots.txt` and works from there. COOP needs HTTPS (or localhost): no HTTPS — no script.
- `'unsafe-inline'` beside such a script is a door: a parser-inserted empty `<script>` has not started and runs the text put into it later, a clone of `<template>` runs its own (12 of 25 kinds in
  three browsers; an SVG script, a quote in the name of an attribute). The scripts that stand on the page get a one-time nonce from the platform, handlers in the markup their hashes: a mistake
  of the parsing then leaves a script idle instead of opening the door. Cleaning the page of empty scripts alone does not hold: a foreign code adds one after the load.
- Who is signed in gets no script at all; he looks «as a visitor» in `sandbox allow-scripts` without `allow-same-origin`. There a file with `integrity` does not load (an opaque origin) and fonts need
  `Access-Control-Allow-Origin`: the platform compares the print itself.
- Leaving the page (`location`) is closed by no header. Only the reading of the text stops it: `ai\SiteScript` of cms-hosting (a real parser, a list of allowed records and names, scopes of names; a name no browser
  knows is a field of one's own data). It is the second layer; tests take a script that is evil on purpose, as if it were passed by.
- What is checked is what runs: the executor gives the text of the file with the page (`scripts: [{src, text}]`), the rules compare it with the print in the mark, the browser runs only that print.
- The engine names a file by a word (`script:calc.js`, as `picture:hero`); the mark is written by the program alone (`page-scripts.mjs`). The word is offered only when the executor, the kind of the site
  (`TargetKind::$scripts`) and the mode all allow it (`agentStart.scripts`), and the skill comes with it: an old piece anywhere means the former rule, not a half of the new one.
- What is wrong with a text the engine wrote is told to the engine, never asked of the person (`agentAct.check`): the person cannot judge code. Corrections are counted (two), then the page is written without the script.
- A script is for the hands of the visitor: he opens, turns, compares, counts the thing the site is about; that may be the main device of the site. A sample of such a scene in the skill was tried by mouse, finger
  and keys in three browsers: horizontal drag with `touch-action: pan-y`, or the phone stops scrolling.
- A page must be whole without its script, and only a program can tell: it is opened both ways as a guest gets it and compared by contacts, heading and amount of text.
- A double of the rules let through what the real ones ask about (a calculator in `<form>`): scenarios of the executor can run with the real rules (`tests/site-rules-http.php` of cms-hosting, `--rules=`).
- A foreign script put by a person must not break because of ours: unknown one beside a mark — ours stays silent.
- A test of a closed door first shows it open: the same attack without the protection must succeed.

## Pitfalls found

- `encryptByKey()` returns binary: the column is `binary()`, not `text()` (utf8mb4 refuses it).
- Several presses creating a project for one record deadlocked in InnoDB on `DELETE … JOIN` of a missing row and `ON DUPLICATE KEY`. A named
  lock per record (`GET_LOCK`), a read before the delete and a plain insert: 96 simultaneous calls, no error.
- Two executors of one Linux user kill each other's launches at start (cleanup of `skai-run-*`): run closed-environment suites one at a time.

## Sets of skills for a site (verified 2026-12-25 on a stand with test doubles, branches `site-skills`)

- One of a project (`SiteSets`, `cms_ai_project.site_set`), chosen by the studio before the site is begun; afterwards 409: the talk and the pages
  already have the marks of the former set. A client's window neither shows it nor sends it: the list of allowed fields drops it, the store refuses it.
- The run keeps the set it has **really** worked with (`cms_ai_run.site_set`). An executor says what it can do (`agentStart.skillFiles`); a set
  that needs more falls back to the ordinary one and that is what is written down, so a comparison never counts the wrong one.
- Skills of a set lie apart (`knowledge/targets/<kind>/sets/<set>/<skill>`): the ordinary glob never meets them, and a file is given only from the
  set of the run. A shared text marks its lines for a set; the text of the ordinary set stays letter for letter.
- Who chooses the look is a field of the set. `look` made by skills carries only what pictures or a drawing need, and the check asks nothing the look does
  not name: every rule of the look must allow for an absent axis. The brief, contacts, private data and motion that can be stopped are asked always.
- Facts of the person, their scenes and the thought of the first screen are of the brief: the same lines and the same check with every set. A skill of a set leans on
  them and does not tell them again. Skills reach an engine as lines of the prompt and through `skill_read`, so switching off the built-in ones of Codex does not touch them.
- A skill of others comes with its commit, licence and NOTICE of what was taken out. What starts by itself (`hooks`), needs the network or a program
  that is not in the closed environment is removed; a program that stays is read first and its imports are pinned by a check.
- A skill has a `label` for the progress of the chat: its code would tell the client what he is not told elsewhere.
