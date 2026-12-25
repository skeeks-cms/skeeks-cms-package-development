# Protection of login codes

Verified 2026-12-25 with `skeeks/cms` 6.4.9.106 (`auth\AuthCodeGuard`,
`AuthController`, `tests/auth-code-guard-stand.php`, both login widgets in a
browser). Public endpoints that send a paid message to an address given by the
visitor are attacked by "SMS bombers": they skip the form and call the repeat
endpoint directly, each time with a new session, so a pause kept in the session
limits nothing.

## Contracts

- **Every login code is reserved before it is sent.** `reserve($channel,
  $recipient, $proofKey)` writes the row first and counts it with the earlier
  ones, then refuses. Call it outside a transaction: the row must be visible
  to other requests and must survive the rollback of a registration. A failed
  sending keeps its place (`markError()`), so an outage is not hammered.
- **Three levels of limits**: the recipient, the IP (IPv6 by /64) and the whole
  site. The site limit is the one that saves money when an attack changes
  addresses and numbers; SMS and calls share it, email has its own, so a
  closed phone login leaves email and password. Administrators are notified
  once a day (kind `auth.code_limit`).
- **A repeated code goes only to the recipient of the first step** of the same
  session (`start()` / `requireStarted()`), in the same normalized form.
- **The browser check needs no template changes.** The guard listens to
  `EVENT_BEFORE_RUN` of the login widgets (class names in `$widgetClasses`,
  subclasses included) and registers the script; the script is a jQuery
  transport for the login URLs that adds the answer to the request. A login
  form that is not one of these widgets must be added to `$widgetClasses`,
  otherwise its requests are refused. The answer is one-time (unique
  `proof_key`).
- **Entering a code**: `AuthController::_checkCode()` checks the lifetime and
  the attempts; a correct code works once. Attempts are counted by an atomic
  update of the row, not only in the session: a session storage without locks
  lets parallel requests read the same counter.
- **Refusals are counters by the hour** (`cms_auth_code_block`), not rows, so an
  attack does not grow the table. Rows of sendings live 30 days.
- **Code before migration**: without the tables the browser check, the first
  step rule, the lifetime and the attempts in the session work; limits do not.
- `CmsSmsMessage::STATUS_SENT` means "accepted by the provider". A handler sets
  `delivered` only when the provider confirmed the delivery.
