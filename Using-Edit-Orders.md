_Edit Orders_ is easy to use; the interface looks similar to the _Customers :: Orders_ processing that is built into Zen Cart. Once the plugin is installed, navigate to _Customers :: Orders_ and click the "Edit" button to view the editable details of the order.

On entry to the Edit Orders tool, you'll see a display similar to:

![image](https://github.com/user-attachments/assets/c67549dc-8cfc-4c9e-b60a-26ddb205a8d8)

From that initial display, you'll make all the edits for the order and, once you're finished, "Commit" the edited order to the database.

## Change an Address
Once you've opened an order for editing, you can edit the customer, billing and/or shipping addresses as needed by clicking the address' "Edit" button. When an address-edit button is clicked, a modal popup is displayed:

|  |  |
| ----- | ----- |
| ![image](https://github.com/user-attachments/assets/51d52fc6-996e-4e0c-8cd3-d2b1d72408ea) | Fields' requirements and minimum lengths are imposed, just like a customer's edit of an address. If an address field is changed, that field's border will change to indicate the change.  Clicking the "Information" icon for a field will display a tooltip that identifies the field's value in the original order.<br><br>Once a change has been made, a "Save" button appears which saves the change(s) for future recording in the database.<br><br>The image to the left shows the EO<sup>5</sup> integration with [VAT4EU v4.0.0](https://www.zen-cart.com/downloads.php?do=file&id=2164). |

## Additional Information
Click on the "Additional Information" heading to toggle the view of that information. Most of information shown in the details is display-only, but you can change the "Payment Method" text &mdash; for instance, to note the check number used to pay the order.  If the order was paid via credit-card, the obfuscated credit-card information displays in this section.

![image](https://github.com/user-attachments/assets/adcb20fc-75d6-4528-a7b9-f9dbffd5a052)

## Order-Update Information
This section has two roles:
1. Displays (or allows change) of EO's product-pricing method; see [Configuration Settings](../Configuration-Settings.md) for additional details.
2. If changes are made to the order, displays an "Update" button that you'll use to review and then commit the changes to the order. 
![image](https://github.com/user-attachments/assets/cd2f8d94-b37a-4fb1-bb5f-886f3f9574a4)

Clicking the "Update" button displays a modal that identifies all changes staged for the order. Click the "Commit Changes" button to (er) commit those changes to the order.

It's at this time that the order's database elements are updated. A status-history record (hidden from the customer's view) is also written to provide a record of the changes made to the order. 

![image](https://github.com/user-attachments/assets/0df1769b-0fbc-45c9-8d0d-89f95b11e3cf)



## Update (or Remove) a Product
To edit an ordered (or added) product's quantity, name, model, price, one-time charges, tax-rate and/or product options (or to remove the product from the order), click the "Edit" button associated with the product.  You'll see a screen similar to the following:

![image](https://github.com/user-attachments/assets/8f296031-6cae-4778-82d0-6d03f3669b92)

You'll see the product's "Original Order" information in the left-side pane and can update that information in the right-side pane. Make your changes and click the "Update" button to stage those updates to the order.

Note:
1. To remove a product from the order, change its **Qty** to 0.
2. A product's Unit Price, Tax and One-Time Charges can be edited only if price-editing is allowed.
3. Changing a product's attributes results in the original product-variant's removal from the cart and the new variant being added.

## Add a Product
To add a product to the order, start by clicking the "Add Product" button near the center of the page.  You'll be presented with a modal popup through which you'll select the base product to be added:

![image](https://github.com/user-attachments/assets/05c673ad-2655-43e9-9b56-e76d94101a60)

You can
1. Choose the product by entering its `products_id`.
2. Searching for the product by its name or model number.
3. Searching for the product by first choosing its "master" category.

Once you've chosen the base product, you can edit the quantity to add and change its name and/or model number.  If pricing-editing is allowed, you can also edit the product's tax-rate and unit price.  If the product has attributes, those can be chosen at this time:

![image](https://github.com/user-attachments/assets/c549a401-3c1c-4abf-a8c9-0f5938d1ae5f)

Make your changes and click the "Add" button to stage that product for addition to the order.

## Order-Totals' Changes
Price calculations for _the majority of_ order-totals are processed by the order-total modules directly and not _Edit Orders_. This helps prevent math errors and ensure consistency. Not all 3rd party order-total modules were written with the capability to be loaded and run against an order from the Zen Cart admin interface.

Many of the common order-total modules are automatically calculated for the order based upon store settings and information present in the order. Automatically calculated order-totals such as ot\_tax, ot\_loworderfee, ot\_subtotal and ot\_total **_cannot be edited or removed_** from an order.

### Add an Order-Total
To add an order-total to the active order's calculations, choose the to-be-added order-total from the drop-down list and click the associated "Add" button:

![image](https://github.com/user-attachments/assets/31e654f2-234c-4395-9772-3bebb489095f)

A modal popup appears through which you can configure the order-total's addition to the order. Note that the information you can enter depends on the order-total itself, not EO!

### Remove an Order-Total
To remove an order-total from the active order's calculations, click the "Edit" button associated with the order-total to view a modal popup containing the order-total's current setting(s).  The total's removal from the order depends on the order-total itself; some totals are removed by changing their value to 0 while others are removed via drop-down selection.

### Update an Order-Total
#### Update Shipping
To update the order's shipping, click the "Edit" button associated with the shipping order-total.  You'll see a modal popup similar to:

![image](https://github.com/user-attachments/assets/6918fca1-db43-42bc-9ed0-a9ebac1e83c9)

Make any changes and click the "Update" button to stage those changes for the order.

#### Update a Non-Shipping Order-Total
To update any other type of order-total, click the "Edit" button associated with the order-total.  If there's no "Edit" button, the order-total entry is not editable!

## Add a Comment and/or Change the Order's Status
To change an order's status and/or add a comment to the order, click the "New Comment" button.  You'll see a modal popup similar to the following, which shows the integration of [Ty Package Tracker](https://www.zen-cart.com/downloads.php?do=file&id=75), v5.0.0 with EO<sup>5</sup>.

![image](https://github.com/user-attachments/assets/2de9dc48-0be7-450f-a807-6b8f665489f8)

Make your changes and click the "Save" button.  The comment and any order-status change is staged for update, waiting for the updated order to be committed to the database. Any comment added is recorded as a separate status-history record from that automatically added by EO.

