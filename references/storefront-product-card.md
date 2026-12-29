# Product card in lists

Owner: `skeeks/cms-shop` (3.2.7.58), `helpers\ProductCard`. Any code that shows a
product in a list, slider, comparison or block takes the answers from it and does
not repeat the rules: whose name, photos and labels to show, whether the price is
visible, "from", old price, percent, stock, button. The amount itself comes only
from `ProductPriceHelper`; there is no second discount formula.

```php
$cardData = ProductCardData::load($models, \Yii::$app->shop); // once per list
$card = new ProductCard($model, $cardData);                   // works without $cardData too
```

## Two results, tested separately

- Object methods (`isPriceVisible()`, `hasOldPrice()`, `getAction()`, ...) serve the
  standard card of `theme-unify-shop`, whose HTML must stay byte-identical. They keep
  its historical behaviour, including the discount badge shown with a hidden price.
- `getVisitorData()` is a flat ready-to-print set for a custom template: `id`, `name`,
  `url`, `price`, `old_price`, `discount`, `price_from`, `unit`, `availability`,
  `availability_code`, `action`, `action_text`, `labels`. With a hidden price it has no
  price, old price or discount. It never contains the purchase price, price type,
  quantity or stores. Values are plain text: escape them when printing HTML.
- `getVisitorMarks()` (favorite, comparison) is personal and separate from the price.
  Photos are files: `getImage()`, `getImages()`; the template picks the size.

Availability never contradicts the button: stock above zero is `in_stock`; otherwise
`on_order` when the action is `cart` or ordering without stock is allowed; otherwise
`out_of_stock`. It is empty without stores, without stock rows and for a product with
offers. A new field of the set must be added to the full-set check of the test.

`Money::__toString()` converts the object itself to the site currency. Compare amounts
before printing and print a clone when the original is needed later.

## No storage of ready cards

Do not keep a rendered card, price, stock, button or mark in a shared cache, a static
field or between visitors, even for a minute. The price depends on the login, roles,
price types, coupon of the draft order, currency, stores and site settings.
`ProductWidgetCache` turns off both widget caches of product blocks for this reason; a
block on another widget or `beginCache` follows the same rule. Prices and stock also
change without ActiveRecord events (GPD receiver, automatic prices, store actions).

## Group loading

A new per-card read belongs in `ProductCardRelations`: one query per list, into the
ordinary relation, never overwriting a loaded one and never filtered. The number of
queries must be the same for 1, 20 and 40 products of every kind: simple, with
offers, an offer, bound to a main product, with labels, with a conditional discount.
The cheapest offer has one condition, `CheapestOffers::query()`; do not simplify its
nested query, equal prices are resolved by the database.

## Checks

- `cms-shop/tests/product-card.php`, `tests/product-card-relations.php`
  (`PRODUCT_CARD_TEST=local`, stand database, transaction with rollback);
- `theme-unify-shop/tests/product-list-item.php [path to cms-shop]`: no shop rules in
  the template, lists and comparison load the data together;
- a change of the card or of these helpers is compared with the previous release byte by
  byte: every visitor, all 32 combinations of the price and cart settings, whole pages,
  MariaDB and MySQL 8.
