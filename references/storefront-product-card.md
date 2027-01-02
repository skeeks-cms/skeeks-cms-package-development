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

## Storing a ready card

The price depends on the login, roles, price types, coupon of the draft order,
currency, stores and site settings, and prices and stock change without ActiveRecord
events (GPD receiver, automatic prices, store actions). So a rendered card, price,
stock or button is never kept by time or tags alone, in a shared cache, a static field
or between visitors. `ProductWidgetCache` turns off both widget caches of product
blocks for this reason; a block on another widget or `beginCache` follows the same rule.

The one allowed storage is a product block of `skeeks/cms-site-blocks`
(`blocks\ProductSource` as a `SignedSource`, see [site-blocks.md](site-blocks.md)). It
rests on two answers, and without either the block is shown and not stored:

- **Whose prices** — `blocks\PriceSet`: price types and discounts of the visitor from the
  same methods the calculation uses, stores, catalogue settings. There is no set for a
  coupon in the cart, a project's own calculation (`helpers\PriceCalculation::isStandard()`)
  or access per record. Finding it creates no buyer, cart or order.
- **What the card is made of** — `blocks\ProductSignature`: the content, not a change
  date, of everything the card reads. A new thing that changes a card goes into the
  signature together with the change; a discount condition by a field the signature does
  not know, and an 18+ product, are not stored. What the calculation takes from memory
  (discounts, price types, settings) is signed from the same objects.

## Products in blocks of a site

`<sx-block type="product">` gives a template the set of `getVisitorData()`, photos,
brand, collection and properties. No price rule lives in the source or in a template.

- `{% cart_button item %}`, `{% favorite_button item %}`, `{% compare_button item %}` are
  the only working buttons. They are drawn at every show from the current decision
  (`getAction()`) and marks (`getVisitorMarks()`), from the storage too. When the product
  cannot be put into the cart, the same tag is a link to its page.
- `assets/classes/ProductButtons.js` sends the ordinary `sx.Shop` requests, so counters,
  the sliding cart and analytics work by themselves, and repaints a mark by the answer
  at every button of the product, standard cards included.
- A refused addition shows the reason once (`Shop.js`) and fires `addRefused` instead of
  `addProduct`; a theme that opened its cart in advance closes it on this event.

### Brands, collections, numbers

- Directories of a shop are common for all sites of an installation. `ShownProducts` is the only place that says which products a site shows now; a brand, a collection and
  every number go through it. The exception is a property «Бренд» or «Коллекция» filled by an editor: a dealer may name a brand without products here.
- Numbers are counted beforehand (`ProductCounts`), refreshed after 8 minutes and never older than 10. Counting on a show of a page is allowed only when nothing is stored.
  Everything else (name, picture, switching off, order) is compared at every show.
- The page of all brands of the theme counts differently: switched off products and variants too.

### Cart, favorites and comparison in the own header

- `HeaderParts` finds the buyer by `findShopUser()` and the order only when `shop_order_id` is set.
- One script, `HeaderParts.js`, updates every `[data-sx-part]` on the page by the events of `sx.Shop`; the standard header keeps its own scripts.
- An answer of the cart must carry the present sum: adding and removing recalculate the order on the spot, a quantity, a coupon and clearing answer by
  `CartController::recalculatedOrder()`.
- A site may have its own header, so the standard one is not shown. A view that needs an icon font or a script registers it itself (`helpers\CompareIcon` of the shop theme),
  at the end of the body, so pages with the standard header do not change.
- `ShopOrder::jsonSerialize()` goes to every page of a buyer. Load relations of the items together there and do not ask a relation whose key is empty: Yii queries it anyway.

## One set, one price, one order

- **Which products are shown** is decided by `blocks\ShownProducts::query()` and the rules of the shop inside it. A section, a brand, a collection, search, blocks and
  every number next to them use it: a second rule makes the number differ from the list.
- **The price** of a card is `getVisitorData()`, of a list ("from") `helpers\ListSummary`. A source, a view or a template has no formula of its own.
- **The order** ends with the number of the record. Without it the loading of next pages repeats and loses products that share a price or a date.
- **Discounts by roles**: `ProductPriceHelper::getUserShopDiscounts()`. A role from `defaultRoles` without a rule is allowed to everyone, so the access manager, which reads
  all its tables, is not asked about it. Do not turn on `enableCaching` of the manager instead: a revoked right would work until the cache is flushed.
- **"Ours on this site"** for brands and collections is `helpers\CatalogProducts::counts()`: a brand is ours when the site shows a product of it now. The
  directories are common and have no site of their own (a section has `cms_site_id`), so the API says «not shown here», never «foreign»: a new brand has no products yet.
  The numbers are kept for up to ten minutes and nothing resets them. **Do not use them for the number over a listing**: after a change of stock it would not match the list
  under it. The listing counts its own query.
- **All numbers of a section** (products, offers, prices, ratings) are read by one pass, `helpers\SectionSummary`. A query more complex than conditions and joins
  (DISTINCT, UNION, HAVING of its own) is counted by the previous code. Both write one cache entry for a day, so values, types and the order of keys must be the same.
  The theme takes the number of the list from `totalOf()`, only when it has been counted in this very request, not read from the cache.
- **Equal products go by number**, and the direction belongs to the list: ascending in the slider of the theme (`TopProductsDataProvider`), descending in blocks
  (`ProductSource`). A shortcut for the first N must give the same order as its full query, ties included.
- "Has a price" is written `price + 0 > 0` on purpose: without `+ 0` MariaDB 10.5 walks the prices of the whole catalog by their index. Check the plan before "simplifying".

## Group loading

A new per-card read belongs in `ProductCardRelations`: one query per list, into the
ordinary relation, never overwriting a loaded one and never filtered. The number of
queries must be the same for 1, 20 and 40 products of every kind: simple, with
offers, an offer, bound to a main product, with labels, with a conditional discount.
The cheapest offer has one condition, `CheapestOffers::query()`; do not simplify its
nested query, equal prices are resolved by the database.
One list property of a product in a card (a label) is read by
`ShopCmsContentElement::getCardEnum()`: it does not load the descriptions of all
properties for the sake of one.

## Checks

- `cms-shop/tests/product-card.php`, `tests/product-card-relations.php`,
  `tests/product-purchase.php` (`PRODUCT_PURCHASE_TEST=local`)
  (`PRODUCT_CARD_TEST=local`, stand database, transaction with rollback);
- `theme-unify-shop/tests/product-list-item.php [path to cms-shop]`: no shop rules in
  the template, lists and comparison load the data together;
- a change of the card or of these helpers is compared with the previous release byte by
  byte: every visitor, all 32 combinations of the price and cart settings, whole pages,
  MariaDB and MySQL 8.
