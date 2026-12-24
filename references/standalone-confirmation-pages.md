# Standalone confirmation pages (a button that grants something)

Verified 19.12.2026 with the OAuth consent screen of `skeeks/cms-oauth2-server`
(`OauthController::actionAuthorize`, `views/oauth/consent.php`,
`tests/consent.php`, `tests/consent-http.php`). The package's `AGENTS.md`
owns the OAuth rules themselves; this file keeps only what any page of this
kind repeats: a page where one click of a signed-in user gives access, spends
a link or confirms an action somebody else prepared.

## The request

- GET shows and never acts. Link previews, prefetch and a link sent to a
  signed-in user must change nothing. The action is the POST of the button
  with CSRF validation. A controller that also serves machine endpoints
  without CSRF switches validation per action in `beforeAction`.
- What is confirmed is what was shown: carry the request in a value signed
  with a key derived from `request.cookieValidationKey` (fail closed when it
  is empty), bound to the user id and the time, and act only on that value,
  never on other POST parameters. Validate the request again at the
  confirmation.
- A guest signs in and returns to the same request. `AccessControl` remembers
  the return address only for GET: a `denyCallback` that calls
  `user->setReturnUrl(request->url)` before `loginRequired()` covers a session
  that ended between the page and its button.
- Keep the page and its confirmation on one action id when the route is in a
  deny list (`Impersonation::$deniedRoutes` matches `Action::$uniqueId`), and
  check `impersonation->isActive()` in the action as well.

## The page

- Standalone view (`renderPartial`, own `<html>`): no site or cabinet layout,
  asset bundles, widgets, toolbar.
- Return it as the response content, not as data:
  `$response->format = FORMAT_HTML; $response->data = null; $response->content = $html; return $response;`.
  A string returned from the action becomes `data`, and response handlers of
  the site append to it — `skeeks/cms-seo` adds the site counters before
  `</body>` (seen on the stand: the Metrika script inside such a page).
  `skeeks/cms-proposal` `ProposalController::page()` uses the same rule.
- Headers: `X-Frame-Options: DENY`; `Content-Security-Policy` with
  `default-src 'none'`, `frame-ancestors 'none'`, `base-uri 'none'` and a
  per-response nonce for the page's own inline `<style>` and `<script>`;
  `Cache-Control: no-store`; `Referrer-Policy: no-referrer`;
  `X-Robots-Tag: noindex`. Do not set `form-action` when the confirmation
  answers with a redirect to another origin: Chromium applies it to the
  redirect.
- Light and dark: semantic `sx-*` classes with the page's own variables;
  `:root[data-sx-theme="dark"]` plus `@media (prefers-color-scheme: dark)` for
  `:root:not([data-sx-theme])`, and a nonce'd inline script that copies the
  cabinets' stored choice (`localStorage['sx-theme-mode']`) to
  `data-sx-theme`. An ancestor with `overflow: hidden` breaks a sticky
  button bar.
- The refusing button goes first in the markup: Enter then refuses.
- Text that came from outside (a client name) is normalized to one bounded
  line without control and direction characters, escaped and labelled as
  not verified. The fact the user must judge (where the access goes) is the
  largest thing on the page.

## The owner's own application

Verified 24.12.2026 (`skeeks/cms-oauth2-server` `OauthOwnAppService`,
`skeeks/cms-ai-service` `ClientSite::ownApp()`). A page written for unknown
parties frightens a person who signs in to the owner's second site. The same
page may speak shorter for an own application when:

- only the configuration of the installation says "own", by an identifier a
  stranger cannot obtain (self-registered ids have their own prefix and are
  refused even when listed); nothing sent by the party and nothing stored
  with it in the database is read for that;
- the short form is shown only when every part of the request is inside the
  declaration (return address as an exact string and https, resource,
  rights); one mismatch falls back to the strict form, never to an error;
- only the words change: the request, CSRF, headers, limits and the rule of
  remembering stay those of every party;
- the generic package knows no application by name: the consumer declares
  the words next to its resources and checks each sentence against the code;
  a phrase that repeats another interface is copied word for word and both
  places name each other;
- the fact a person must see (the address of the site) is still shown by the
  server itself, not only inside the configured words.

"Another account" on such a page is one more decision of the same form: POST
with CSRF and the signed request, the logout on the server, the return
address rebuilt from the signed value. Use the response's own redirect for a
route in an array (`Yii::$app->response->redirect()`, as
`User::loginRequired()` does): `Controller::redirect()` resolves it from the
current module (`cms/cms/auth/login`). Never carry a decision in a hidden
field: clients and test helpers copy all hidden fields of a page and would
send it; make it the value of the pressed button, and put a secondary button
into a form of its own (`form="…"`) after the main one so that Enter keeps
choosing the refusal.

## Tests

The real controller runs in an isolated `yii\web\Application` on SQLite with
a memory session and a request whose method, query, body and URL the test
sets; one session object is one browser. Check on the HTML that every
`<script>` carries the nonce and no tag has `src`, `href` or `on*` — inside
tags only, since escaped outside text may contain those words.
