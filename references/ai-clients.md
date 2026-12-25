# SkeekS AI for clients: spaces, profiles, the closed CRM

Verified 2026-12-23 on branch `ai-client-core` of `cms-ai-service` (`Space`, `Clients`, `Gifts`, `ClientModels`, `ClientView`) and `cms-hosting`
(`QuickSiteTarget::describeFor`), step К1-1 of platform-plan `crm/ai-client.md`: suites `client-stand`, `client-gift-stand`, `client-migration-db`, each rule switched
off in turn is caught by them; the bridge of `cms-ai` 1.4.0 over HTTP without a change of it. Real engines — not run. Params and operations — README of `cms-ai-service`,
«SkeekS AI для клиентов».

## Whose data

- `space_deal_id` of a project, a chat and a run: NULL — the studio, else the client's service (`cms_deal`). No foreign key: `ON DELETE SET NULL` would hand a client's
  chats to the studio.
- The space is chosen by the entry point (`Space`), never read from the request's data. Nobody chose — the studio: former entries need no change and cannot see
  clients' rows. The key that authenticates a call may choose it: the link key of a run does (`RunCredentials::linkedRun`).
- Rights are asked on every operation, not when the space is entered: somebody taken out of the company loses it in the middle of a session and of a run.
- An employee in a client's profile is a client. Ask `Projects::isAdmin()`, not `user->can(ADMIN)`: the second is still true there.
- A key a person sends (`clientKey`, `key` of a project) is looked up inside the space only.

## Who comes in: dealAccess and nothing beside it

Verified 2026-12-24, step К1-5 (`Clients::admits`, `uses`, `people`, `Gifts::letIn`, `ClientLetInForm`; suites `client-access-stand`, `client-gift-stand`, `client-stand`,
`client-api-http`, `client-card-http`; nine rules switched off in turn are caught). It replaces «everybody of the company by default» of 1.6.0: the owner wants one mechanism of access
for all services. The column `cms_ai_account.client_people` stays unread for the way back to 1.6.0.

- A package area on a service: `dealCondition($user, AREA, LEVEL, 'd')` for the person's list and for one service, `usersQuery($deal, AREA, LEVEL)` for the people of a service. A setting of
  the package's own beside it is a second answer to «who has access», which `explain()` and the card do not show.
- Being a contact of the company gives nothing: a full grant, a role with the area or the area itself, on the service or on the whole company. Taking a person out of the company removes his
  grants in the core, so there is no condition on `cms_company2user`.
- The door is one query: the active account AND (params OR a service open to him). A service that is over lets in too: he has to read why. The condition of services never asks about the door.
- A grant may be on a personal service of another person: «his own» is `cms_company_id` NULL and `cms_user_id` = he, not the first alone.
- What is given once (a gift) asks for every service of the person, also one closed to him or not connected yet (`Clients::standing`): otherwise closing his service in its card earns
  him another one with new units.
- `openByDefault` false and a type without rows: write the levels the core areas have now together with the new one, or `saveTypeOpenLevels()` closes them.
- An employee's «let in» is not a list of people but an ordinary personal service, made under the same lock as the automatic one: two employees, a repeated form and the person's own first
  message make one. The key of the form is the key of the journal's entry, so a repeat finds what it has made.
- A window opened from a record (`let-in?lead=`) takes the person from that record on the server; the number in the form is ignored. It asks for the deal and the person among those the
  employee sees, no permission of its own.
- Before tightening who has access, count: a read-only command with numbers per service (with access, contacts without) lets the installation be checked before the update.

## A model that is not for a site, and a dear continuation

Verified 2026-12-24 on branch `model-choice` (`ClientModels`, `ChatResume`; suite `client-models-stand`, ten rules switched off in turn; part `models`
of `browser.py` of `cms-ai-client`). Settings — README of `cms-ai-service`.

- A rule belongs to the row of the model and is off by default. The service refuses, the window only shows: `available` false with a reason. A model hidden without a reason (another
  engine) and one closed with it are different things for the window.
- Never replace the model of a chat in silence. The state offers the fitting one together with `modelNotice`; an order without a model in such a chat is refused, not moved.
- Refuse after the search for a repeat: an accepted order must get its run whatever the rules are now.
- A price that depends on time is sent as «after N seconds»: the page stays open for hours. The threshold has a floor — what the alternative (a new chat) costs itself.
- A new field of the state goes to `ClientModels::STATE` and to the lists of keys in `units-window-stand`.
- A new field of `agentStart` (`audience`: client | employee) is safe with an older executor: it reads named fields only. The texts that rely on it change after the executor.

## Rules, one place each

- No CRM: a predicate asked at three moments — the run is made, handed over, reads through the bridge. A key put into the row by hand is not sent. A proposed action
  in the CRM is dropped when it arrives and refused when confirmed.
- The payer is a function of the space, before any other rule; «no account» is a refusal, never a fallback.
- A site: opened to the service by an employee with rights to both, the same client (`TargetKind::describeFor`), the service working. One rule for the choice, the hand-over and
  each write. While a site is opened to a client, no project of the studio can take it, and the other way round.
- Counting for limits: clients' runs leave the studio's counts, places at the executor are counted and taken under one named lock (two jobs took the last one
  otherwise).
- What a client receives is a list of allowed fields, not a list of removed ones.

## Once for a person

- Decide under a named lock taken before the transaction (REPEATABLE READ would read a snapshot from before the wait); keep unique keys behind it.
- «One gift for a phone» needs every confirmed phone of the person written, not the one used: otherwise the second number gives a second gift.
- Accept orders of one service one by one: lock the account first in the transaction, then look for a repeat, then count the running ones. Without it four first
  messages all passed «one at once».

## Looking at a client's data

Its own class with reading methods only, its own permission AND the ordinary visibility of the deal; the line of the journal is written before the content is read.

## A resource of its own at the sign-in server

Verified 2026-12-23, step К1-2 (`ClientSite`, `ClientApiController`; suite `client-api-http`, `skeeks/cms-oauth2-server` unchanged).

- A resource, its scope and the scope's name on the consent screen are configuration (`oauth2Server.resources`, `scopeLabels` with the whole scope as the key). Keep the
  first resource first: a request without `resource` means it. The package's resource comes after the MCP ones only while its config is merged later; the suite checks it.
- Registration of applications is open, so resource and scope say nothing of who asks. An interface for one site checks the client of the token too.
- `isForResource()` accepts a token without a resource: an interface of its own refuses such tokens itself.
- One constant client: an id without the prefix `oauth_` (the cleanup never touches it), `scope_mode` fixed, the secret printed once. «Выйти» ends one family of tokens,
  `OauthConnectionService::revokeConnection()` ends them all.
- A key of a bearer interface is the only identity: switch the session and auto login of `user` off and drop the cookies the site's components have set.
- Operations are a constant list; the test compares it with its own list of numbers of another person, so a new one cannot be forgotten.
- The pace of polling belongs to the server's answer (`poll`). An answer costs the start of the site (about 150 ms on the stand, 26 queries), so the pace is the load.

## A request of a guest becomes a deal

`SiteRequests` (`site-request`) serves a page of ours on another installation where nobody has signed in. There is no person, so the
site is the one who is told: `Basic` with the number and secret of its constant sign-in client; the pair opens this operation only. Every site of ours has a client of its own (`ClientSite::CLIENTS`). Unlike the
signed-in request the typed phone is a contact of the deal, as in every public form. The visitor's address comes as a hash and stands in `source_ref`
before the key: the limit of an address is a prefix of an indexed column, the repeat is told by the key alone (a phone changes networks).
Repeats and limits are counted under one `GET_LOCK`; a suite that sends only equal requests at once does not see that lock missing — send different ones.
The page itself owns the CSRF token, the check of `Origin` and the escaping. Next to addresses given to clients (`*.skeeks-site.ru` is one site for a browser)
the token's cookie is `__Host-` and `Origin` must equal the page's own address.

## A request of a signed-in person becomes a deal

`ClientRequests` over the core's `CmsLeadService` ([lead-ingestion.md](lead-ingestion.md)), reusable for any interface with a person's key:

- `source_ref` holds the person and his key, so repeats and daily limits are counted by the deals themselves, under a named lock taken before the count.
- Contacts are the confirmed ones only, each validated first (one wrong old phone fails the whole creation). A typed phone is a line of the text: the inbound
  queue finds clients by contacts, and somebody else's number would tie the deal to that client.
- The answer is the same for a new request and a repeat and names no deal. The consent is kept with the server's time.
- An operation allowed behind a closed door is the exception in the list; the test walks the whole list with the door closed.

## A client's files in the CRM

Text is encoded. HTML — `srcdoc` of an iframe with an empty `sandbox` and a policy of its own; by an address only `attachment` with `default-src 'none'; sandbox`. An action
of a card that takes a number of a chat checks that it belongs to the service in the address.

## The site between the browser and the CRM

Verified 2026-12-23, step К1-3 (`skeeks/cms-ai-client`: `Session`, `Crm`, `ClientController`; suites `site-http`, `browser`).

- The browser talks to its own site only. Keys lie in a table, encrypted with two halves: the number from the cookie and the site's key — a dump of the base opens nothing.
- One place renews a key: under `GET_LOCK` of the session, the row read again, the new pair stored before its first use. Eight requests at the end of a key renew it once.
- The token endpoint answers 400 for a spent or revoked key and 401 for a wrong secret of the site. Only 400 signs a person out.
- Yii writes cookies into error records and signs their values: hide them before anything can fail, and take the number out of the signed value when a test looks a row up.
- The site of the chat is the owner's own application: its sign-in shows the short consent screen in the words of `ClientSite::ownApp()` when the return
  address is listed in `cmsAi.client.site.redirectUris`; the contract is in [standalone-confirmation-pages.md](standalone-confirmation-pages.md), "The owner's own application".
- A consent is remembered for return addresses of this computer, so a stand shows no consent screen the second time; a public address asks each time.

## Signing in to another site in a small window

Verified 2026-12-24 (`cms-ai-client` `login.js`, `window/return.php`, `tests/login.py`; Chrome and Firefox).

- A real window (`window.open` in the click itself), never a frame: the consent page forbids framing. The plain link stays the way for phones, blocked windows and
  modified clicks.
- Open an empty window, set its `opener` to null, then lead it to the sign-in: the handle tells whether it is blocked or closed, and the other site cannot move the page.
- The end is told by `BroadcastChannel` (same origin only) with a random word of the page that asked, the result and its text; no code, key or person. The window closes
  when the page has answered; nobody answers — it stays with a button.
- How the sign-in was begun is kept with its `state`, not read from the return address. Tabs sign in side by side: keep a few starts, each used once.
- An answer to a request with a former session must not delete the cookie: another tab may already hold the new one under the same name.
- The sign-in page of `cms-theme-unify-v2` sends people to the cabinet and overwrites the return address; `for=app`, which `cms-oauth2-server` adds, keeps it and removes
  the header and footer.

## One window for employees and clients

- `window.js` of `skeeks/cms-ai-client` is the only window; `skeeks/cms-ai` includes it. The differences are one object, `window.sxAiHost`; its defaults are the employee's window.
  The client's side translates operations and fields instead of branching in the window. A change of the window is checked on both.
- The window's prefix is `sx-ai-`: a page around it uses another one (a body class `sx-ai-site` had taken a rule of the window).
- A published directory of assets holds scripts and styles only: a stand serves it as a link.
- Limits count by service: with one run at a time colleagues of one company wait for each other, and suites with people of one service go one after another.

## Files named in an answer

Verified 2026-12-24 (`appendAnswer`, `answerFile`, `openFiles` of `cms-ai-client`; `tests/links.py`).

- The engine names files by the paths of its closed environment: `/work` — the draft of the chat, `/project` — the project, read only. Nobody but the window knows them; a person sees the name.
- Whether a name opens something is decided by the list «Файлы» gives this person, never by the address: a wrong or foreign path finds nothing. A way out (`..`, also `%2e%2e`) and
  folders of the machine are text at once. An address that only may be a file (`labtile.ru`) stays as written until it is found.
- Words of a file link need no warning (it opens a file of the chat); links to sites keep theirs: two functions, the second is not loosened by the first.

## Pitfalls found

- `Yii::$app->user->can()` caches answers until the identity is set again: a test that gives a right must sign in anew.
- Suites on one database deadlock on the hidden project of user 1 (`INSERT … ON DUPLICATE KEY UPDATE`): run lanes on copies of the database.
