# Payment allocation (bills, services, client advance)

Verified 2026-11-30 on the skeeks.com Windows stand with `skeeks/cms-shop`
(`payment\PaymentAllocator`, test `tests/payment-allocation.php`, 36 checks on
a copy of the production database) and `skeeks/cms` (amount columns of the
service links). Package-level code layout: `cms-shop/AGENTS.md`, section
«Оплата счёта и разноска платежей (П4б)».

## One service

Every way a payment reaches a bill — the payment form and API field `bills`,
the suggestion «Привязать к счёту и услуге», the «Разнести» screen, the MCP
tool `shop_payment_allocate`, online payment gateways — goes through
`PaymentAllocator`. Do not mark a bill paid or write `shop_bill2payment` rows
from a controller, a gateway, a job or a project; add a caller of the service
instead.

## Amounts and old records

- `shop_bill2payment.amount` is the part of the payment applied to the bill,
  `source` says who applied it. `NULL` is an old link: the whole payment counts
  for that bill, as before allocation existed. Old links are never recomputed;
  history is not rewritten.
- `shop_payment.allocated_amount` `NULL` means the payment is not allocated by
  amounts (no bills, or old links). A payment with old links stays on the old
  rules until a person sets amounts for it.
- `shop_bill.paid_at` keeps its meaning «paid in full» (two-decimal comparison,
  `ShopPayment::isAmountEnoughForBill()`); reports, filters, the feed, AI reads
  and hosting keep reading only it. `paid_amount` is the total paid when the
  bill has at least one amount link, otherwise `NULL`.
- Money is compared and allocated in kopecks; payment and bill must be in the
  same currency, no conversion. A cancelled bill receives nothing.

## Rules of automatic allocation

- Candidates: bills already linked to the payment and open bills of the same
  payer (`PaymentBillSuggestion::payerCondition()`), visible to the employee
  (`forManager()`), in the payment currency; the oldest bill (created_at, id)
  first.
- Each bill gets `min(its remaining amount, money left)`. Not enough — the last
  bill is paid partially. Left over — the rest of an incoming payment is the
  client's advance (`amount − allocated_amount`); an outgoing payment's rest is
  just unallocated.
- An advance is applied to a later bill as an ordinary link of the same payment
  with `source = advance`, oldest payments first. Only payments in the new
  mode are advance; never sweep old payments without links.
- A person may set amounts by hand (manual allocation replaces the whole
  allocation of the payment). Reducing a fully paid bill removes `paid_at`.

## Splitting a bill between services

`dealShares()`: bill lines with `shop_bill_item.cms_deal_id` go to their
service; the rest of the bill goes to the services without own lines (or to
all) in proportion to the service tariff (`cms_deal.amount`), equally when all
tariffs are zero, kopeck remainder to the largest share. A one-service bill goes
to that service whole. The cached results are `cms_deal2bill.amount` and
`cms_deal2payment.amount` (core tables, filled by the shop service). People
correct the split by assigning lines to services, not by typing shares.

## Repeat protection and events

- Every write is an operation with an event key, unique in
  `shop_payment_allocation_op`; a repeated key returns the stored result and
  changes nothing. Screens put a random form key into the event key; API
  callers pass `idempotency_key` with `confirm=true`; gateways use
  `gateway:<payment>:<bill>`.
- `PaymentAllocator::EVENT_BILL_PAID` / `EVENT_BILL_UNPAID` (class-level
  `yii\base\Event`, `AllocationEvent` with `bill` and `eventKey`) fire once per
  transition after the outermost transaction commits
  (`Connection::EVENT_COMMIT_TRANSACTION`). Every transition is written to
  `shop_payment_allocation_op` in the same transaction with its own random key
  (`bill-paid:<bill>:<random>`: paying again after an unpay is a new
  transition), and only transitions whose row survived the commit are
  delivered: a rolled-back savepoint inside the caller's transaction removes the
  row and the event. Subscribers (service renewal, client notifications) are
  idempotent by `eventKey` and re-read the bill.

## Invariants found by the independent review (2026-12-01)

Each is covered by `cms-shop/tests/payment-allocation-review.php`.

- **One payment, one bill per kopeck.** The sum of all links of a payment never
  exceeds the payment, checked after every write, including partial writes that
  leave other links untouched. An allocation limited to chosen bills first
  subtracts what the payment already gave to other bills.
- **Explicit unlink beats the gateway reference.** When the link of the payment
  in `shop_bill.shop_payment_id` is removed, the reference is cleared too;
  otherwise the implicit gateway row would keep the old bill paid while the
  money moved elsewhere. A historical bill with only the reference stays paid
  on ordinary saves.
- **Direction.** A client bill is paid by an incoming payment; a bill whose
  payer is our own contractor (a supplier's bill) by an outgoing one. Manual
  and API writes refuse the other direction; links made in the form get 0.
- **Source data changes.** Changing a bill amount recalculates «оплачен», the
  paid total and service shares. The currency or direction of a payment with
  amounts, and the currency of a bill with payments, cannot change until the
  links are removed.
- **Concurrency.** Inside an allocation transaction the payment, then all
  touched bills (new and removed links) are locked in id order, and bill links
  are read with `LOCK IN SHARE MODE`: under REPEATABLE READ a plain read after
  waiting for a lock would still see the old snapshot.
- **Rights.** An employee may write only links of bills visible to them —
  new, kept and removed ones; advance takes only visible payments; API
  responses show hidden bills of a payment only as an id with `hidden`.
- **Kopecks.** Money split between services is distributed in whole kopecks
  with the largest remainders, so the parts always sum to the split amount.
- **Rolling out.** Code updated before the migration keeps the old rules and
  never touches the new columns (`PaymentAllocator::isReady()`). The migration
  refuses `safeDown()` once any link has an amount: the old rules would read
  every link as the whole payment.
- **Public pages.** A partially paid bill never sends the client to a gateway
  for the full amount and shows the bill total, the paid part and the
  remainder separately.

## RelationalBehavior and junction rows with data

`RelationalBehavior` deletes and re-inserts every junction row of a relation
whose set of ids changed. A junction table that carries data (amounts,
sources) loses it on such a save. Snapshot the rows in `EVENT_BEFORE_UPDATE`
and restore them for the links that remain after the save; behaviors attach
before `init()` handlers, so the rows are already re-inserted when
`EVENT_AFTER_UPDATE` handlers of the model run.

## Screens and API

- Payment card: «Разнесение по счетам» with editable amounts, «Разнести
  автоматически», the unallocated rest. Amount inputs are rendered without
  group separators; the server parses `5 000,50` with any Unicode spaces.
- Bill card: paid of total, remaining, payments with amounts and how, «Зачесть
  аванс клиента», «Распределение по услугам».
- Company and client cards: block «Расчёты» (debt, overdue, advance); service
  card: «Оплата услуги» — both through `CrmCardBlocksWidget::EVENT_BLOCKS`
  ([crm-card-blocks.md](crm-card-blocks.md)), visible to an administrator or
  an employee who sees the whole client (`CrmAccess::seesWholeClient()`).
- MCP `shop_payment_allocate`: preview without `confirm` runs in a rolled-back
  transaction; `shop_payment_get` returns `allocation` (mode legacy /
  not_allocated / amounts, free amount, links).

## The payer of a bill is the payer of its payment

Verified 2026-12-01 (`cms-shop` `payment\PayerCheck`, test
`tests/payer-check.php`, 15 checks; a read-only reconciliation of production
through REST found 20 real mismatches among 129 suspicious bill↔payment pairs).

- The payer of a bill is `shop_bill.sender_contractor_id`; acts and UPDs made
  from the bill take their buyer from it (`ShopDocument::createFromBill()`). The
  payer of an incoming payment is its `sender_contractor_id`.
- The actual payments of a bill are its links plus a historical gateway payment
  referenced only by `shop_payment_id`; the card, the action and the SQL filter
  use the same set. Our own contractor (`is_our`) is never a client payer.
- A payment payer is *recognised* when it is set and is not a bank intermediary.
  A card transfer from a person comes with the bank's INN, and statement
  importers that look contractors up by INN glue all such payments to one
  contractor named «БАНК//ФИО//ИНН//адрес//». A contractor whose name contains
  `//` is an intermediary; checks stay silent about it. Importers must not
  attach such payments to the bank: take the person's 12-digit INN from the name
  (an existing contractor only), otherwise leave the payer empty.
- One check (`PayerCheck`) serves every place: a new bill (default payer is the
  client's contractor that paid last; a warning when the chosen contractor never
  paid while others did — never a ban), every way a payment is linked (manual
  allocation, the suggestion, online payment, API), a document made from a bill
  (a warning at the buyer field) and the bill list filter (`mismatchCondition()`,
  computed in SQL, no stored flag).
- «Сделать плательщиком счёта» (`applyPaymentPayer()`, an event key in
  `shop_payment_allocation_op`) changes the bill payer only while the bill has
  no non-cancelled documents; it refreshes the payer snapshot explicitly
  (`ensureSnapshotData()`), because `save(false)` skips validation handlers.
  With documents the mismatch is shown and the bill appears in the filter «не
  совпадает, есть документы» for the accountant. Online payment never changes
  the bill.
- **Every entry to a gateway.** The order payment entry (`OrderController::actionPay`)
  checks before calling the handler: a paid order or an order with a paid or
  partially paid bill shows a page, not a gateway session. Off-site payment
  methods (an order paid in Yandex) are not affected: the check runs before the
  handler.
- **Gateway notifications.** A provider repeats a notification until it gets
  «OK»: one provider payment is one `ShopPayment`. The handler locks the bill,
  looks the payment up by the provider id stored in `external_id` (and the pay
  system), answers «OK» to a repeat without changes, handles a bill without an
  order and catches `\Throwable` with a rollback. Verified with
  `cms-shop-paysystem-tinkoff/tests/notify-repeat.php`.

## Invariants from the second independent review (2026-12-01)

Covered by the «второе ревью» part of `payment-allocation-review.php` and by
`cms-shop-paysystem-tinkoff/tests/notify-repeat.php`.

- **Old data counts as spent money.** A historical gateway payment referenced
  only by `shop_bill.shop_payment_id` is turned into an ordinary amount link
  (`implicitGatewayBills()` / `materializeGatewayRefs()`) before any allocation
  of that payment, and plans subtract it. A payment with old links without
  amounts cannot get a new bill through the form or API (`bills` validator):
  the old rule would count the whole payment for the new bill as well; amounts
  are set explicitly first. Keeping the old list is allowed.
- **Every «paid» transition is recorded**, also when a gateway or other code sets
  `paid_at` itself: the bill records a transition on its own update unless the
  allocator made it (`PaymentAllocator::isInternalUpdate()`).
- **Every event is tied to a journal row.** `allocated` carries the operation key;
  a rolled-back preview or savepoint removes the row and the event.
- **Reducing a bill releases money.** The excess above the new amount is cut from
  the newest amount links and becomes the payments' unallocated rest (advance).
- **Cards show what is recorded.** «Оплачено за услугу» sums the per-link kopeck
  split, the same numbers as `cms_deal2payment.amount`.
- **Bill lines are identified by id.** The bill form posts the line id; the line's
  service is restored by id only (a foreign or unknown id gives no service, names
  are matched only for rows without an id).
- **Gateway notifications are authenticated** before any status is processed:
  the terminal key of the bill's pay system and the provider signature over the
  root fields with the terminal password (`TinkoffPaysystemHandler::isNotificationValid()`).
  Only the same provider payment id is a repeat; another confirmed payment for an
  already paid bill is recorded as a separate unlinked payment (an overpayment
  for the accountant), never dropped.

## Invariants from the third independent review (2026-12-01)

- **Online payment allocations are fixed.** Automatic allocation (with or without
  a bill list) first reserves what the payment gave by online payment — a
  historical `shop_payment_id` reference or a link with source `gateway` — and
  never moves it; writes keep the `gateway` source.
- **A gateway confirmation covers only the remainder.** If part of the bill was
  paid another way, the gateway payment gets the remainder on the bill and the
  rest stays its unallocated part (client advance); the bill total never exceeds
  the bill.
- **Old provider records count as repeats.** Before treating a confirmation as a
  new payment, payments of the bill whose `external_data` holds the same provider
  payment id (written before `external_id` was filled) are matched, and the id
  is written to `external_id`.
- **One split of a bill's payments between services** (`dealPaymentSplit()`): all
  payments of the bill as the bill counts them (amount links, old links as the
  whole payment, a historical gateway reference), in order, capped at the bill
  amount, each split in whole kopecks by the still unpaid part of each service
  share. Both `cms_deal2payment.amount` and the service card use it, and a change
  of one payment of a bill recalculates all its payments.
