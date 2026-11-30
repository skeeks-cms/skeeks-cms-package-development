# Storefront checkout contacts

`skeeks/cms-shop` owns checkout contact preparation and validation. Order contacts
are a snapshot for this purchase; changing them must not silently edit the
account or another customer's profile. `ShopOrder::applyCheckoutContacts()`
accepts only the four `contact_*` values. Explicit string values win, including
blanks; an omitted value falls back to an existing order value and then a
nonempty profile value. Never replace entered order contacts with an empty
profile during checkout.

`SCENARIO_CHECKOUT` enforces the site's required contact fields even when the
buyer is signed in. Default administration and phone-only one-click scenarios
keep their existing rules. Run checkout validation before setting `is_created`.

`skeeks/theme-unify-shop` sends the buyer's visible `[data-field]` inputs from
`#sx-client-block` in `contacts` with the final checkout POST. Field autosave
alone is insufficient: the final field may still be focused or its request may
not have completed. Both guest and authenticated inputs need the same save
hooks, field mapping and escaped values. Keep existing wrappers/classes so
project CSS remains compatible.

A standard theme update reaches CSS-only project customizations. A project
that copies the PHP cart template must update that copy too; a vendor update
cannot replace it. A missing client payload remains supported through existing
order/profile values, but does not waive mandatory contact validation.

`cms-shop/tests/checkout-contacts.php` exercises the actual checkout action with
isolated order persistence and a capturing mailer. It checks incomplete/full
profiles, explicit contact precedence, required and malformed values, account
isolation, one-click compatibility and one notification to the entered email.
An intercepted send verifies dispatch, not SMTP delivery. A real delivery test
needs an explicitly supplied test recipient; never send to the affected buyer
or create a real paid order just to exercise this regression.
