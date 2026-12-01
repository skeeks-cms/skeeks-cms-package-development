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
  `yii\base\Event`, `AllocationEvent` with `bill` and `eventKey`
  `bill-paid:<bill>:<paid_at>`) fire once per transition, after the outermost
  database transaction commits (`Connection::EVENT_COMMIT_TRANSACTION`); a
  rollback drops them. Subscribers (service renewal, client notifications)
  must be idempotent by `eventKey` and re-read the bill.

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
