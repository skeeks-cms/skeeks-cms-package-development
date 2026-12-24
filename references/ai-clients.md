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

## Everybody by default on top of dealAccess

A package area never opens by itself and a contact without a grant gets nothing ([deal-client-access.md](deal-client-access.md)). A service whose people are «all contacts»
keeps both: openness stays with `openCondition()` (the type and the deal), and «all» is a setting of the package's own record, joined with it in one condition —
contact of the company AND (`all` OR `dealCondition()`). No grants are written for everybody: they would open the deal in «my services», need care at every new
contact and hide who was really given a right. `explain()` does not know these people: a card has to say it in words.

`openByDefault` false and a type without rows: write the levels the core areas have now together with the new one, or `saveTypeOpenLevels()` closes them.

## Who comes in

Verified 2026-12-24, step К1-5 (`Clients::admits`, `ClientInvites`, `AiClientInvite`; suites `client-trial-stand`, `client-gift-stand`, `client-stand`, `client-api-http`, `client-card-http`).

- The door is one query: the active account AND (params OR a trial access OR a service of a company open to him). The condition of services (`services()`) never asks about the
  door, `uses()` asks both: otherwise they call each other.
- A service of a company lets in and replaces the personal profile, also when it is over: the person must be able to read why. The list of profiles is then never empty.
  Code that falls back to `personal` has to ask `hasCompany()`; what gives something once asks it again under its lock.
- The end of an access and work under way are two questions. A run the executor already has is served to its end: the observer asks with `$going`, requests of the executor
  itself carry it in the space chosen by their link key (`Space::going`), only while the run is active. A check of the door on that way without it kills the run halfway.
- A list people are put on: rules in the model (`save()` under a named lock, asked again in `beforeSave()`), `delete()` writes who and when instead of deleting, a nullable
  `current` in the unique key keeps one live row and any number of former ones. The standard section over it needs no actions of its own.
- A window opened from a record (`create?lead=`) takes the person from that record on the server before validation as well; the number in the form is ignored.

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
- A consent is remembered for return addresses of this computer, so a stand shows no consent screen the second time; a public address asks each time.

## One window for employees and clients

- `window.js` of `skeeks/cms-ai-client` is the only window; `skeeks/cms-ai` includes it. The differences are one object, `window.sxAiHost`; its defaults are the employee's window.
  The client's side translates operations and fields instead of branching in the window. A change of the window is checked on both.
- The window's prefix is `sx-ai-`: a page around it uses another one (a body class `sx-ai-site` had taken a rule of the window).
- A published directory of assets holds scripts and styles only: a stand serves it as a link.
- Limits count by service: with one run at a time colleagues of one company wait for each other, and suites with people of one service go one after another.

## Pitfalls found

- `Yii::$app->user->can()` caches answers until the identity is set again: a test that gives a right must sign in anew.
- Suites on one database deadlock on the hidden project of user 1 (`INSERT … ON DUPLICATE KEY UPDATE`): run lanes on copies of the database.
