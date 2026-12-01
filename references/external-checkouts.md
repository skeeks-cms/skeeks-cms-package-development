# External checkouts: orders placed outside the storefront

Verified with `skeeks/cms-shop-ycp` (Yandex Commerce Protocol, stand test
`tests/api-stand.php`, 72 checks, 30.11.2026). An external checkout (a
marketplace or search engine button) calls the shop's API, the buyer pays
there, and the order is fulfilled by the shop.

## Guest price without a session

`cms-shop` `helpers\GuestPriceHelper` is the one price for a visitor outside
the storefront: the cheapest type price a guest may buy
(`getMinProductPrice(false)` — `false` instead of a `ShopUser` keeps the
visitor cart and session closed), then product discounts of the guest role in
`ProductPriceHelper` order, rounded as the storefront shows it
(`roundShown`, 2 digits, HALF_EVEN). The Yandex feed
(`cms-export-shop-yandex-market`) delegates to it when present, so feed, card
and API prices match. Do not call `ProductPriceHelper`, `minProductPrice`
without an argument or `ShopOrderItem::recalculate()` from an API request: they
read the web user and the session cart.

## Feed extension

`ExportShopYandexMarketHandler::EVENT_OFFER` (`YandexMarketOfferEvent`:
`element`, `xoffer`) runs after an offer is built. A package attaches a
class-level handler in its bootstrap (`class_exists` of the event class keeps
older feed versions working) and appends elements through
`$xoffer->ownerDocument`. Its own failure must not drop the product from the
feed: catch and log. Modifications carry `group_id` = parent product id.

## Placing the order

- The API path disables session, auto-login, CSRF and cookie validation in the
  package bootstrap, before anything reads `Yii::$app->user`
  (`$app->request->pathInfo` can throw outside a real request — guard it).
- A draft `ShopOrder` (`is_created = 0`, not linked to a `ShopUser`) is the
  external session's order; its id is the number the buyer sees. Draft lines
  take the prices accepted by the external system (`amount`, `discount_amount`
  per unit, `vat_rate`); order totals come from `ShopOrder::recalculate()`,
  which sums stored lines. Unpaid drafts older than 3 days are removed by the
  shop maintenance (`deleteEmptyCarts`).
- Delivery and payment get their own handlers registered in
  `shop.deliveryHandlers` / `shop.paysystemHandlers` and an inactive
  `ShopDelivery` / `ShopPaySystem` (`component` = handler key) created on
  demand: never offered on the storefront. The delivery checkout model stores
  the external price and returns it from `getMoney()`
  (`supportsAutomaticCalculation()` stays false), writes address fields in
  `modifyOrder()` and shows the external data through `getVisibleAttributes()`
  — the order card prints those values as HTML, encode them.
- Placing sets `is_created = 1` and `external_id` (unique per site) with
  `isNotifyEmailCreated`, `isNotifyChangeStatus`, `isNotifyEmailPayed` false
  when the external system notifies the buyer; the shop letter is sent by the
  package with the `create-order` template. An online payment is a bill from
  `PaysystemHandler::getShopBill()`, a `ShopPayment` with the transaction id in
  `external_id`, `bill->paid_at`, `order->paid_at` (as
  `cms-shop-paysystem-yapay`).
- «Канал заказа» (`shop_order.channel`, cms-shop 3.2.7.52): `site`,
  `one_click`, `cashier`, `admin`, `external` + `external_system` (code of the
  package, e.g. `ycp`); old orders stay NULL. Set it with
  `setChannelIfSupported()` (the column may arrive after the code) and name
  the system for the order list in `params['shopOrderExternalSystems']`. It is
  where the order was placed, not «Откуда узнали» (`CmsLeadReferral`).
- Not released (cms-shop branch `ycp-order-item-vat`, held back from 3.2.7.52
  until the theme labels the line «в т.ч. НДС»; in master a non-zero
  `vat_rate` is still taxed as 18 %, so a package must not write it there).
  VAT of a line: `ShopOrderItem::recalculate()` takes the product `ShopVat`
  rate only while the order is not placed and only when VAT is included in the
  price (`vat_included` ≠ `N`); `getMoneyVat()` = price × rate / (100 + rate),
  empty rate — no tax (the behaviour of every old line). Bills and checks do
  not read it (`ShopBillItem.vat_name` is separate). Verified by
  `cms-shop/tests/order-vat-stand.php`.
- Statuses have no codes in `ShopOrderStatus`: map them in package settings;
  an empty mapping only appends a dated note to the order comment.
- Repeats of the external system are idempotent by its session/order ids under
  `MysqlMutex`; the stock check and the reserve of a site run under one more
  site-wide mutex. A soft reserve of the package is subtracted only from the
  stock it reports to the external system.
