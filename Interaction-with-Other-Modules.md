The following is a list of some commonly installed 3rd party Zen Cart modules (plugins) known to be compatible with Edit Orders. The list is mainly confined to 3rd party plugins which also affect customer orders or placing customer orders. Please refer to the appropriate module for further notes and instructions (if any).

Order-total modules are used to change the total cost of an order. _Edit Orders_ uses the same order-total modules as the storefront checkout process. Most of the order-total modules which ship with Zen Cart have been validated and work as expected (ot\_coupon, ot\_gv, ot\_loworderfee, ot\_shipping, ot\_subtotal, ot\_tax and ot_total). Both `ot_subtotal` and `ot_total` must be enabled for _Edit Orders_ to function correctly.

## Order-Total Modules: Changes Required

If an order-total module requires a form-input, that module will require changes for use with Edit Orders<sup>5</sup>.  Specifically, an order-total must:

1. Declare itself as a `credit_class` module.
2. Include a publicly-scoped array named `eoInfo`. This array enables EO to communicate with the order-total regarding the total's inclusion in the order as well as the total's current title and value.

```php
public array $eoInfo;

public function __construct()
{
    ...
        
    $this->eoInfo = [
        'installed' => false,
        'title' => $this->title,
        'value' => 0,
    ]
}
```

You can refer to the `ot_misc_cost.php` and `ot_onetime_discount.php` order totals that are part of the Edit Orders distribution as well as [`ot_priority_handling`](https://github.com/lat9/priority_handling), v2.0.0 or later, for examples of the usage.

## Local Sales Tax
_Edit Orders_ has been validated with _Local Sales Tax_ v2.3.5 or newer installed; previous versions are not supported. To integrate the two plugins, you'll need to copy the file `/includes/functions/extra_functions/functions_local_sales_taxes.php` to `/YOUR_ADMIN/includes/functions/extra_functions/functions_local_sales_taxes.php` for that order-total module to "find" the functions it needs!

**Note:** The tax rate shown next to individual products reflects _only_ the Zen Cart configured tax rate. It does not include any tax rates defined by _Local Sales Tax_. The sales tax rate cannot be adjusted by _Edit Orders_ for the Local Sales Taxes module.

## Other Modules (Troubleshooting)
Because _Edit Orders_ loads the same order-total modules as the storefront checkout process, all enabled modules must be able to be loaded and processed from the store's Zen Cart admin-console. Because Zen Cart traditionally does not use those modules during admin-level processing, many 3rd-party order-total modules were designed without the authors taking this into consideration.

The most common symptom caused by a problematic order-total module (when editing an order) is the presentation of a "blank" page when adding a product to (or updating) the order. In most cases taking a look at the generated [debug log](https://docs.zen-cart.com/user/troubleshooting/blank_page/) provides valuable insight as to how to correct the underlying issue. Another option is to disable all add-on order-total modules and then enable them one-by-one to determine which order-total module is causing the blank page.

Here are some common causes of issues with 3rd-party order-total modules and possible corrective actions:

1.  The order-total's installation includes additional storefront functions.
    * Copy the order-total's function file(s) to your store's `/YOUR_ADMIN/includes/functions/extra_functions` directory.
2.  The order-total has not been updated for use with EO<sup>5</sup>.