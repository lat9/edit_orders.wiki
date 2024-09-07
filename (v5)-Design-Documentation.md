v5.0.0 and later of Edit Orders is delivered as a Zen Cart encapsulated plugin and changes its processing to
- Re-use any `orders_products` table entries, where possible.
- Use AJAX to enable an admin to make all changes necessary, committing those changes only when satisfied with the outcome.
- Run under zc210 and later without core-file changes.
  - Will run under zc201 with various zc210 PRs required.
  - Might run, but isn't supported, on Zen Cart versions prior to 2.0.1.

This version will address these GitHub issues:
- https://github.com/lat9/edit_orders/issues/242
- https://github.com/lat9/edit_orders/issues/239
- https://github.com/lat9/edit_orders/issues/145
- https://github.com/lat9/edit_orders/issues/59
- https://github.com/lat9/edit_orders/issues/58