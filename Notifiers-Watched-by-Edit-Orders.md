Edit Order's admin-level observer "watches" for the following notifications, enabling integration with a base Zen Cart without core-file modifications:

| Notifier | Issued by | Description |
| ----- | ----- | ----- |
| NOTIFY_ADMIN_ORDERS_EDIT_BUTTONS | orders.php | Enables _EO_ to insert its 'Edit' button at the bottom of an order's detailed (full) display. |
| NOTIFY_ADMIN_ORDERS_SHOW_ORDER_DIFFERENCE<sup>1</sup> | orders.php | Enables _EO_ to insert its 'Edit' icon as part of the orders' listing display. |
| NOTIFY_ADMIN_ORDERS_MENU_BUTTONS<sup>1</sup> | orders.php | Enables _EO_ to insert its 'Edit' button at the top of the currently-selected order's sidebox display. |
| NOTIFY_ADMIN_ORDERS_MENU_BUTTONS_END<sup>1</sup> | orders.php | Enables _EO_ to insert its 'Edit' button at the bottom of the currently-selected order's sidebox display. |
| ZEN_GET_TAX_LOCATIONS<sup>2</sup> | functions_taxes.php | Enables EO to override the order's tax-locations based on address changes. |
| NOTIFY_OT_SHIPPING_TAX_CALCS<sup>2</sup> | ot_shipping.php | Used by _EO_ to override the order's shipping-tax calculations when an order is updated. |
| NOTIFIER_PLUGIN_HELP_PAGE_URL_LOOKUP<sup>2</sup> | functions_help.php | Enables an information-icon to link to EO's GitHub wiki from the admin's Edit Orders page. |
| NOTIFY_ZEN_IS_LOGGED_IN<sup>2</sup> | functions_customers.php | Enables EO to indicate that, while an order is being edited, a customer is logged in. |
| NOTIFY_ZEN_IN_GUEST_CHECKOUT<sup>2</sup> | functions_customers.php | Enables EO to indicate that a guest is currently logged in, if the current order was placed by a guest-customer. |
| NOTIFY_ORDER_CART_ADDRESS_OVERRIDES<sup>2</sup> | order.php | Enables EO to override the addresses used in an order's update. |
| NOTIFY_ORDER_CART_AFTER_ADDRESSES_SET<sup>2</sup> | order.php | Enables EO to override the taxable country/zone used in an order's update. |
| NOTIFY_ORDER_CART_ADD_PRODUCT_LIST<sup>2</sup> | order.php | Enables EO to override products' pricing during an order's update. |
| NOTIFY_ORDER_CART_EXTERNAL_TAX_RATE_LOOKUP<sup>2</sup> | order.php | Enables EO to override products' tax-rates and descriptions during an order's update. |
| NOTIFY_ORDER_CART_FINISHED<sup>2</sup> | order.php | Enables EO to set the overall order's weight during an order's update. |
| NOTIFY_ORDER_QUERY_ADD_PRODUCT<sup>2</sup> | order.php | Enables EO to set each product's `master_categories_id` during order reconstruction. |

Notes:

<sup>1</sup> Configuration-dependent

<sup>2</sup> Observed only during Edit Orders' processing.