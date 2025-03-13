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
