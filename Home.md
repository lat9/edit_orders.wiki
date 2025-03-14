***Note***: The wiki articles for EO<sup>4</sup> have been moved to https://github.com/lat9/eo-4-wiki/wiki.

_Edit Orders (EO<sup>5</sup>)_ is a Zen Cart admin module that allows administrative users to edit a customer's order to:

* Change the customer, billing or shipping information
* Add, delete, and edit products in an order
* Update product quantities and pricing
* Modify product attributes
* Add, delete, and edit order totals

## EO<sup>5</sup> vs. EO<sup>4</sup> Differences

<details>
    <summary><b>Making Changes to the Order</b></summary>
    <p>Using EO<sup>4</sup>, you entered <b>all</b> the changes and then clicked the "Update" button. For EO<sup>5</sup> you enter the changes <em>individually</em> and a temporary copy of the order recalculates so that you can see the result before you actually commit the changes to the order.</p>
</details>

<details>
    <summary><b>Order Updates</b></summary>
    <p>Using EO<sup>4</sup>, an edited order was <em>re-generated</em>, resulting in products being removed from the order and then re-added.  EO<sup>5</sup> modifies existing `orders_products` records if only the product's name and/or quantity is adjusted and adds/removes those records only if a product was added or removed from the order, respectively.</p>
</details>

<details>
    <summary><b>Uneditable Orders</b></summary>
    <p>Various things can happen to an order after it's placed by the customer.  The following conditions result in an order that is not editable by EO<sup>5</sup>:</p>
    <ol>
       <li>The <code>$_GET['oID']</code> value is not associated with an order in the store.</li>
       <li>The site's <em>Configuration :: My Store</em> <b>Display Prices with Tax</b> setting is different from <b>Display Prices with Tax Admin</b>; for EO, they must both be either 'false' or 'true'.</li>
       <li>The country referenced in one of the order's address elements is no longer enabled for the site.</li>
       <li>A product in the order no longer exists in the site's database.</li>
       <li>A product attribute for an ordered product no longer exists in the site's database.</li>
       <li>A product's "tax_description" or "tax_rate" cannot be determined from the information recorded in the database.</li>
       <li>The order's shipping "tax_description" or "tax_rate" cannot be determined from the information recorded in the database.</li>
    </ol>
</details>