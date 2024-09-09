v5.0.0 and later of Edit Orders is delivered as a Zen Cart encapsulated plugin and changes its processing to
- Re-use any `orders_products` table entries, where possible.
- Use AJAX to enable an admin to make all changes necessary, committing those changes only when satisfied with the outcome.
- Run under zc210 and later without core-file changes.
  - Will run under zc201 with various zc210 PRs required.
  - Might run, but isn't supported, on Zen Cart versions prior to 2.0.1.
- Reuse (as much as possible) the Zen Cart base installation of the `order` and `shopping_cart` classes, recognizing the possible situations:
  - A coupon was applied to the original order, but either the coupon has expired or its number of uses has been exceeded.
  - A product or product-variant in the order has been removed from the site.
  - A product in the order was on special/sale when the order was placed, but the special/sale has expired.

This version will address these GitHub issues:
- https://github.com/lat9/edit_orders/issues/242
- https://github.com/lat9/edit_orders/issues/239
- https://github.com/lat9/edit_orders/issues/145
- https://github.com/lat9/edit_orders/issues/59
- https://github.com/lat9/edit_orders/issues/58

Additional notifications to consider:
- `shopping_cart.php`
  - NOTIFIER_CART_GET_PRODUCTS_END
  - NOTIFIER_CART_SHOW_TOTAL_END
  - NOTIFIER_CART_SHOW_TOTAL_BEFORE_DISCOUNT_END
- `Product.php`
  - NOTIFY_GET_PRODUCT_OBJECT_DETAILS_NOT_FOUND
  - NOTIFY_GET_PRODUCT_OBJECT_DETAILS
- `functions_attributes.php`
  - NOTIFY_GET_ATTRIBUTE_DETAILS
  - NOTIFY_ZEN_HAS_PRODUCT_ATTRIBUTES_CHECK
  - NOTIFY_GET_ATTRIBUTE_DETAILS_BY_ID