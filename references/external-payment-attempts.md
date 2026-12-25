# External payment attempts

A merchant payment session and a shop order are different identities. Keep an
attempt's external identity durable before sending a creating HTTP request.
After a lost response, query that same identity before deciding whether to
create anything; provider idempotency prevents a second remote session for it.

Serialize interactive retries by the shop order with a cross-process mutex.
Keep provider HTTP outside database transactions. A short transaction may
retire a confirmed terminal attempt and create its successor; commit that local
identity before the remote creation request. Keep the retired attempt and its
external identity for history and later provider callbacks.

Only an authoritative provider status may authorize replacement. A local link
TTL, an API outage or an unknown/malformed response is not proof that payment
cannot still complete. A pending cooling period remains pending. Recheck local
payment state after the provider lookup before creating a successor, and never
replace an authorized, captured, refunded or otherwise settled attempt.

Verified by `cms-shop-paysystem-yapay/tests/payment-retry.php`: remote status
recovery, durable identity before POST, provider duplicate response, terminal
rotation, unchanged cart, paid-state changes during lookup, pending cooling
period and the mutex acquisition boundary. Provider-specific status names and
retry behavior belong to that package's README.

## A provider that issues the payment identity itself

YooKassa returns the payment id only in the creation answer, so the durable
identity before the request is the bill. Verified by
`cms-shop-paysystem-yookassa/tests/payment-stand.php` (2026-12-25):

- Put the bill id and its random `code` into the provider metadata. A
  notification finds the bill by the remembered payment id, otherwise by this
  mark, so money paid on an earlier payment page is not lost. The state, the
  amount and the mark itself are read from the provider API, never from the
  notification body.
- The idempotency key is derived from the request and the number of known
  attempts: a repeat after a lost answer gets the same payment.
- One merchant account serves more than the site (invoices made in the provider
  cabinet, a cash desk, another site). A payment that is not ours is answered
  with success and an info record: an error makes the provider repeat it for a
  day and hides real failures.
- Book a bill under a row lock. A second successful payment of a paid bill and
  another amount are reported to administrators, not booked.
- Never write the merchant's secret key into a log.

## Paid operations on the studio's own provider account

An operation that spends the studio's balance at a provider (a domain
registration at a registrar) follows the same rules and adds three verified in
`cms-hosting` 2.10.0 (`RegRuRegistration`, `DomainRegistrationOrders`,
`tests/domain-registration-form.php`):

- The provider's public test pair works only on a local stand and a live pair
  only outside it (`SKEEKS_LOCAL_STAND`): the stand database is a copy of
  production, so a stand must never spend real money even with a copied
  configuration. Orders are stored per environment.
- The employee's confirmation (payment received from the client) is the
  asked-for state; the web request only queues one job with one attempt. The
  job re-checks preconditions, persists `sending` and drops personal data before
  the first mutating call, and sends once. A refusal with a known code ends the
  order (nothing charged); no confirmed answer ends in `unknown` and is resolved
  only by a provider lookup the employee starts, never by a resend.
- The provider's answer amount (`payment`) is the recorded cost, not the price
  list of the provider API.
