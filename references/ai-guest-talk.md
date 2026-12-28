# A talk with a guest before the sign-in

Since 2026-12-28 the CRM side of this is the closed package `skeeks/cms-skeeks-site`, installed on skeeks.com only ([ai-extensions.md](ai-extensions.md)); classes `Talk*` and `Site*` named below are there.

Verified in source on 2026-12-25: `skeeks/cms-ai-service` (`Talk`, `SiteTalkRules`, `TalkContacts`), `skeeks-ai-runner` (`talk.mjs`),
`skeeks/cms-ai-client` (`talk/`, `TalkController`). The design is `cms-skeeks-site/docs/talk.md` (any talk) and `docs/site-talk.md` (of a site), fields are in its `docs/client-api.md`.

## The talk and what it is about

Verified 2026-12-28, branch `site-split` of `cms-skeeks-site` (`tests/talk-border.php`; 628 requests to the model are byte for byte the same before and after the split).

- Two parts, one direction: `src/talk` (the switch, limits and money, consent, marks, files, keeping, direct questions, addresses, the list, the request) knows the abstract `Scenario` only;
  `src/site` implements it (`SiteScenario`) and may use the talk. The class is named in params (`skeeksTalk.scenario`), never by the talk.
- Words about the thing and its price, the rules of the model, the fields and the fallback phrases come from the scenario. What the assistant is, whose models are behind it and where the words go
  are the talk's: a scenario cannot forget them.
- The model is asked by the talk alone. A scenario says what fits a field (`value`), what must not be promised (`promised`), what else is wrong (`troubles`) and what to say instead (`ways`).
- Nothing in the contract for later: a method is added with the place that calls it, and the test fails for an idle one. It also fails for a class of the scenario named in the talk, comments included.
- Moving such code: record the requests to the model and the answers to the page of the whole suites before and after, and compare them; the suites alone do not see a changed prompt.

## Borders

- A guest never gets an engine: `POST /talk` of the executor is words in, one JSON object out. No folder, tools, launch environment or CRM. The key is the
  gateway provider's own file, and `talk.url` must be of the same origin as its `baseUrl`. The talk has places of its own, never those of runs.
- The service owns the rules, the limits and the state; the executor owns the key and «has the person said it» (`heardAs` of `brief.mjs`). Do not write
  that comparison in PHP. The scheme, the needs of a kind and readiness are `SiteBrief` and `SiteKinds`; the model's «done» means nothing.
- The site owns the page, the Origin, the token and the consent. The key of the talk lives only in an HttpOnly cookie; journals get `***`.
- An executor without the talk, a limit, the money, a failure and the switch all end the same way: `form.reason`, and the page shows its ordinary form
  with the person's words. There is nothing else to handle.

## Contracts

- **Contacts are marks.** Phone, mail and messenger are replaced before the model and kept as marks in the talk and the brief; the real ones are put back for the
  person and for the deal. A contact field takes only a mark the program has made. Give the model a mark for every kind of contact a person may name:
  without one it invents a mark.
- **The words and the brief agree.** A field was refused while the reply says «записано» → one repeat with the reason, then the program's own reply. Test both what is
  shown and what is kept.
- **No circle.** The program asks again about a field once; then the person's own words are taken with a note. A field asked twice without an answer is not asked again.
- **Facts are added, not replaced.** Everything that is the person's alone is a line of `content.facts` (scenes are made of them, `SiteBrief::scenes`); the model sends new lines only, so
  the program merges them and removes one only by `forget`. The executor names what the last words tell and the brief lacks (`untold`); the service reminds the model once, at once: the
  words are erased with the talk. The first answer survives a failed reminder.
- **Figures: a retelling is not an invention.** «Полторы тысячи» is 1500, «с полдевятого» is 8:30, 12.06 is «12 июня». Keep samples in both directions; a year nobody has said is dropped.
- **Encrypted with the visitor's key.** The database has the hash of the key and a ciphertext, so a backup of the base does not outlive the promised day in readable form.
  The price: an employee cannot look at a talk that is not sent.
- **Whose model it is** is said only in the document of the consent, a page of the site with its edition: no page or no edition — no talk. The program does not pass a reply that
  names a provider or denies there is one, and adds the address of the document when the person asks.
- **Money is reserved before the call** by one `UPDATE … WHERE spent + :c <= :limit` and corrected by the reported usage. No usage reported — the reserve stays.
- **Counting talks**: under `GET_LOCK`, by the browser and by the address (an HMAC with the site's key; IPv6 by /64). An erased talk keeps its row without words until
  its day is over, or erasing would be a way around the limit.
- **A database error holds the words** in its message: `run()` writes only the class, the code and the line; the deal is made inside an outer transaction, because
  `CmsLeadService` writes the failed statement when it retries by itself.

## Who speaks

Verified in source on 2026-12-27: `TalkRules` (`helper`, `greeted`), `SiteTalkRules` (`untrue`), `Talk::helper()`.

- The site names its assistant (`cmsAiClient.talk.helper`: `{name, he}`), the service has no name of its own. The name goes into the rules of the model, so only a word or two of letters is a name;
  anything else is ignored and the talk goes on without one.
- The page greets and introduces, the talk does not do it again. The studio speaks as «мы»; people are named only when asked, and then the answer is the truth even if the model dodges.
- What the program must say itself (who the assistant is, the address of the consent) is taken away from the model: not in its rules, not in the former replies it is shown. Its own words of the same are cut, so the truth is said once
  (`TalkDirect`, checked on answers of a real model, 2026-12-28).
- A model rewrites addresses with a wrong letter. Every address of its reply, buttons and ideas is compared with those the program knows; an unknown one is never shown, whatever it resembles.
- A short question («сколько стоит?») is about our site and not about the business of the guest: decide it by a closed list of words, tell the model what is meant and check that the answer has it.
- A fallback phrase must not swallow the answer to a direct question: first what is true in the rejected replies, or the answer of the program, then the question.
- A false alarm of a check costs a second call and a worse reply: «люди всё проверяют» was taken for «всё собрано». Judge the text of a reply, not the fields the model claims to ask of.
- A check of an untrue promise needs samples in both directions: the site's own terms («готовый сайт работает бесплатно») and the person's business («заказ за 10 минут») must pass.

## Giving the ready site to the client

Verified in source on 2026-12-28: `SiteHandovers`, `SiteHandover`, `TargetKind::open()`.

- The row of the order (`cms_ai_site_order`) with `state = done` means that the site was made, not that it is ready. Ready is the brief `made`, the site on by the CRM's own data and, at the moment of sending, an answer 2xx.
- Only an employee sends, by the common window (`client-sends.md`). Who and when is written on the row in the transaction of the message.
- A date told to a client is the date of the service: `SiteHandoverTerm` puts the promised day into `cms_deal.end_at` only when the message is `sent` or an employee confirms, once, and never over a term, bill or payment that is there.
  A text with another date is refused.
- What the term does belongs to the hosting (`HostingLifecycleJobHandler`): the site is switched off after `end_at` and on again only when `end_at` is ahead — an emptied term does not switch it on.

## A site after it has been given

Verified on 2026-12-28 (`cms-ai-service` `SiteLife`, `SitePaid`, `SiteRemoval`; `tests/site-life-stand.php`, ten processes at once on one bill, the removal by the real `site:delete` among 14 sites).

- **There is no renewal of services by payment in the CRM yet (П4).** Only services of sites made by a request are renewed, by a subscriber of its own; do not widen it to other services without the owner's decision.
- A subscriber of `PaymentAllocator` events needs three things: a row unique by bill and service written in the transaction of the change (the events may repeat), a periodic look over the bills (an event dies with its process between the commit and
  the delivery), and a mark on the bills paid before it appeared, or the first pass renews them backwards.
- The term is counted from the day of the payment (`shop_bill.paid_at`), not from the day the CRM has learned of it: from the end of the term when it was not over that day, else from the payment.
- The price of a period is in the service (`cms_deal.amount`): a bill of its multiple is so many periods, a smaller one and any bill of a service without a price renew nothing and tell the employee. The service of a site made by a request is
  created with the price of the project (params `skeeksSite.price`, or `cmsAi.client.siteOrder.price` of the server above it); the code has no figure, and without one the card says so before anything is pressed; nothing writes the price afterwards but a person. A price starts nothing by itself: no code of the CRM makes bills, sends reminders or
  switches services off by `amount`.
- The same number is promised by the page of the site (`Offer::YEAR` of skeeks-site-portal, another installation): change both together. The page sends its terms with every talk, and `SiteOrders::differs()` writes a warning when the prices part.
- `paid_at` taken off never shortens a term or switches a site off: the employee is told. A refund is an outgoing payment (`is_debit = 0`) and leaves the bill paid. A bill our own contractor pays may be tied to a service too: it is not the client's money.
- A notice of a term is keyed by the end it is about. When the end changes, the unread rows are marked read: a delivery that waits for the morning asks the row again and does not go.
- A notice needs a chain of recipients that ends with the administrators; an employee who works no more is passed over.
- Nothing irreversible is done by a schedule. The window shows what will be gone, the server asks everything again on the press, and the queued job asks the decisive fact (the same `end_at`, still over) once more right before the command.
- `development` of a site ends when the client surely has the link, once: `TargetKind::given()`; an employee may put the mark back and no later handover takes it off.
- Do not join tables of different packages by a string column: their collations differ between installations (`Illegal mix of collations`).

## Thinking with the person

- An idea of the assistant is a wish, not a fact: `pages.ideas` after the person's own yes, `pages.refused` after his no. The model's word about the consent is checked against his message;
  grounds of a section are only `about`, `goal`, `contact`, `content`.
- The end is his: «хватит» is understood by the program, and after it a question in the reply is refused.
- A long talk is cut in steps of ten messages, or the provider's cache is lost at every message; the check of facts still has all his words.
- Columns `description` and `source_data` of a deal hold 64 KB: a longer value is a refused deal, not a cut one. Whatever goes there passes `TalkRequests::fitted()`.
- Examples in the rules are repeated by the model word for word; the guard against telling the rules skips what is in «».

## A site the guest likes

Verified in source on 2026-12-26: `sample-look.mjs` of the executor, `SiteTalkLooks` of the service.

- One loader: `web-view.mjs` with its `study` hook. The program measures (pixels, DOM), the model only names the subject, the mood and the devices.
- The words of a stranger's page go to a call of its own, without the talk, the brief and its rules. What comes back is a value of a closed list or a short device that has passed `clean()`; the
  sentence for the guest is put together by the program. Never hand the page's text or an unchecked answer to the model of the talk.
- `seen` is for closed lists only. A device is in the brief (`look.moves`) only after the guest's word; an answer in one press is written down by the program, not by the model.
- A result that comes later is collected by a request with the key: a background job cannot write into words sealed with the visitor's key.
- Runs go first: a look waits for the browser of the runs, is refused when the memory is short, and its limit is given back when the fault is ours.

## His own present site

- `SiteTalkOwn`: read deeper than a sample, but nothing gets into the brief without his «да»; a price needs a yes of its own. The steps are the program's words, and a pending step waits
  through any question of his in between (`talk.step`), it is not derived from the last message.
- Contacts on the pages are marks before the extraction; the executor checks every value against the page text sent as `heard`.
- What stands in the way is only what has been measured, on a phone opened as a phone: a narrow window accuses sites that choose the page by the name of the browser.
- The reply is checked for sense (`SiteTalkSense`): no word of a site nobody has opened, no telephone before the matter and the look are clear, no question twice running.

## Checks

`tests/site-talk-http.php` needs the real executor of the branch behind a fake provider whose next answers are scripted; run it on a base of its own, it empties the
tables. A race test needs answers that really cost what was reserved, otherwise it passes without the condition it is about.

## The brief sent by a person who signs in, and made into a site by an employee

Verified 2026-12-26 on a stand with a test double of the model, branches `talk-to-staff` (`Talk::sendAs`, `ClientSite::allows`, `SiteOrders`; suites `talk-send-http`,
`site-order-stand`, `site-order-http`, `talk-login.py`; five rules switched off in turn are caught).

- One interface, two sites: what a key opens depends on the client it was given to (`SITE_OPERATIONS`), not on the scope alone. A person let into the chat has no chat by the key of
  the page that only sends a brief. Its consent screen has words of its own: the words of the other site would promise access there is not.
- The intention outlives the sign-in in the storage of the tab, never in the address. It is spent before it is acted on, bound to the press in this tab and to 15 minutes; a sign-in in
  another tab or a change of account sends nothing by itself.
- Whatever fails after the sign-in is told: a page that waits for the CRM and gives up in silence loses the brief for the person.
- A sign-in needed for one action is closed by the site when it is done.
- A deal of a signed-in person has the confirmed contacts of his account; what he has typed is text (the inbound queue finds clients by contacts).
- A deal's own data written by a guest is checked by the scheme again when it becomes a brief of a project.
- Words of a guest in a chat of an employee: the project never gets the key of the CRM, in no mode (`RunCredentials::allowed`), asked at every one of its moments.
- A thing made of several parts by one press: a row per source record, a named lock, each step saved when done and able to find what it has made. The name is written before the thing is
  made and wiped on a refusal, or a repeat adopts somebody else's thing with that name.
- `TargetKind::make/made/forOwner` — how a package lets sites of its kind be made for a client; the service knows nothing of hosting.
- Messages of a chat reach the engine by 1500 letters at most (`agent.mjs`): longer words go in several messages.
- Yii has no `ServiceUnavailableHttpException`: use `HttpException(503, …)`. The wrong class turns a refusal in words into a 500, and only in the case that is rare.

Verified 2026-12-26, branches `talk-brief-gaps`:

- One message with everything in it makes the model write a priced service into the facts as well. The program compares (`SiteTalkFacts::distinct`), after every answer and every corrected line: a fact goes only
  when all of its words are in one service, goods or contact line; a word more and it stays.
- What is missing is said beside the button that sends, with a way to write it in; above a long list it is not read. The card of the deal says it first, and by the brief of the project once there is one.

## One field, one voice, one look of every chat

Verified 2026-12-26 in Chrome and Firefox, branch `talk-brief-gaps` of `cms-ai-client` (`src/chat`, suites `talk.py`, `voice.py`).

- What chats have alike (the field, the microphone, sending, messages, the line of waiting) is one module; a window adds only its own. A copied field parts from the first within a week.
- Moving rules out of a style changes their order: a rule of the common file that must win over a later one needs the class of the box in its selector.
- A dictation is stopped by dropping it before `abort()`: results and `onend` of a former one are ignored, or late words come back into the field that has been sent.
- A field is freed at once when a message is sent; the message with its number is kept apart till it is taken in, so what is typed meanwhile and what has failed do not overwrite each other.
- Waiting has to move and to change its words. A still grey «печатает…» in the look of an ordinary message is not noticed, all the more when the answer takes a second or two.
- A window over the whole page is a step of the history: «Назад» closes it, closing takes the step back. The keyboard of Android does not change `dvh`; the height comes from `visualViewport`.

## Files of a guest and «Создать сайт»

Verified 2026-12-26, branches `talk-create-files` (`TalkFiles`, `TalkPaper`, `SiteTalkOffer`; suites `site-talk-files-http`, `site-order-stand`, `talk.py`, also in Firefox; every rule broken in turn is caught).

- A file is what its contents are; the ending of the name is written by the program. A picture is drawn anew (the place of the shot goes, the turn of the phone is applied first), a document is kept byte for byte.
- A file of an anonymous person is read by PHP only, never by a program of the execution machine. Not read is not refused: it is still a file for the employee, and the person is told.
- Text of a document is what the person has said (`heard`) and data, not instructions; contacts in it become marks. The model gets names of pictures only and asks; numbers it gives back are checked.
- Multipart puts the key of the talk into `$_POST` and names into `$_FILES`: the log target writes these with every error. Clear both as soon as they are read.
- `ClientText` replaces a refusal that has «сотрудник», «администратор» or a name of an engine by common words: write refusals of the client interface without them.
- The row first, then the file; the sweep also erases files without a row. Files go into the storage before the transaction of the deal and are taken back when it fails.
- Uploads go one by one: two at once would begin two talks. Suites and browser stands must not share the folder of files, or a check fails on what the other has left.
- When a thing may be offered, the program decides by the brief; names of sections are no content.

## Consent by sending

Verified 2026-12-26, branches `talk-first-step` (`Talk::ask/line/given`, `ClientRequests::consent`; `talk.py first` in both ways, also in Firefox).

- The way and the words of a consent are written down by the site from its own settings; the browser only says that it was given and how it was asked. The two differ — the page is old: it is asked to refresh, or a consent nobody has given would be recorded.
- The line stands where the button is, so that one is never seen without the other: beside it on a wide screen, above it on a phone. Under the button it was below the fold at 1440×900.
- Only a page that shows the line may send at once (`open(text, from, {send: true})`). A button elsewhere on the page opens the window and sends nothing.

## A character of the site in the window

`TalkWidget::$helper` (name, figure, avatar) is empty by default and the window is then the same as before. The window tells what the assistant is doing (`sx-talk-helper`: idle, listen,
think, speak, glad, hidden) and moves the figure between the beginning and the bar; the picture, its motion and its loading are the site's. The figure is hidden from a screen reader,
the states it shows are already told by the window's own status line.

## After the brief: a bot link is a key to the deal

Verified 2026-12-27, branches `talk-thanks` (`TalkAfter`, `chat\Invitations`; suites `site-talk-after-http`, `talk-thanks.py`, Chrome and Firefox).

- The site makes the links once, after the deal is committed, and keeps them sealed with the key of the talk; a repeat of `send` or `state` makes no new keys. No messenger, no bot or a failure means no button, never a refused request.
- The page has the link only during the press: `href` holds the bare address of the bot, the QR code is a canvas, events and storages carry names only. Counters of outbound clicks and session recorders read `href`.
- A link may be passed on: the greeting of the bot says nothing of the record. The second person who opens it gets nothing.
- The key of the talk outlives the sending by a day. New words typed after it need that key dropped first, or they come to the talk that has been sent.
- The window gives a place (`thanks`) and an event (`sx-talk-thanks`); the figure, the voice and the way of the site are the site's.
