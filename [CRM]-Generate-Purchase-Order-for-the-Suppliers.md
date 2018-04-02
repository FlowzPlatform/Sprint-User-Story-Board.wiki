###  Purchase Order

As a Distributor,
- I need an Interface so that I can easily generate PO to any contacts (Supplier).
- I should be able to configure the frequency of auto-generated PO from settings.
- I should be able to send the PO to the supplier by email.
- I should be able to make payment to the invoice if the supplier issues an invoice against the PO.
- I should be able to see the list of generated PO and search / sort them.

As a Supplier,
- I need to receive the email with the generated PO link and I should be able to view it without any
login/signup process.
- I need to be able to edit the PO and I need to be able to configure the payment configuration there
and generate Invoice for that PO.
- I need to be able to track the activities of the invoice.


### Simple Flow Diagram

![](http://res.cloudinary.com/flowz/image/upload/v1522627537/crm/documentation_images/Flowchart.png)

### Order list in the CRM will have a PO generate Button to manually generate PO. 
![](http://res.cloudinary.com/flowz/image/upload/v1522627539/crm/documentation_images/order_list.png)

### Manage & Send PO to supplier screen - 
- An order can generate multiple PO to multiple suppliers.So when someone generates any PO it will fetch the suppliers and the product details info and split them into different cards.(showing in the image as follows)
- The supplier information fields are editable, Distributor can change the supplier on the fly while generating PO.
- The fields Showing in the PO list can be edited.(except SKU and Product name/images)
- The distributor can see the product and order detail in view more section (showing in the image as follows)
- The distributor can not add a product from here.If he needs to do that he/she can go to the website and generate an order from there.

![](http://res.cloudinary.com/flowz/image/upload/v1522628747/crm/documentation_images/generate_PO2.png)

### Settings screen and dashboard menu
- Add a submenu in settings section and categories all the settings (showing in the image as follows)
- Add Received PO list and raised PO list in the left menu bar (showing in the image as follows)
- In PO settings section the user can configure the mode of PO generate (manual/auto), set frequency (in case of auto), set PO download formats, add default thank you note in the footer, add shipping process(buyer or seller) etc (There will be more, we will add gradually).

![](http://res.cloudinary.com/flowz/image/upload/v1522627537/crm/documentation_images/POSettings.png)

### Settings Revised version
![](http://res.cloudinary.com/flowz/image/upload/v1522627539/crm/documentation_images/settings.png)
### PO raised List
- PO list will be shown in a table format and it will have a view detail mode
- the fields will be as follows-
   1. Company Logo (Distributor)
   2. Company Name (Distributor)
   3. P.O Generate Date
   4. P.O. Number #
   5. To (Supplier Address)
   6. Ship To
   7. Qty
   8. Item (SKU) #
   9. Product Name
   10. Product Detail
   11. Unit Price
   12. U/M
   13. Line Total
   14. Sub Total
   15. Grand Total
   16. Status / Track of PO

 