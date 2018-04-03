## **Product data sync to Sage and ASI**

Supplier should be able to sync his product data on ASI and SAGE portal 

## ***Flow diagram for Product Sync***
![Flow Diagram](https://res.cloudinary.com/flowz/image/upload/v1522744830/product-doc/PDM-Data-Sync.png)

## ***Layouts***
* supplier can sync as below wire-frame
![Sync Data](https://res.cloudinary.com/flowz/raw/upload/v1522749556/product-doc/Sync-to-ASI-SAGE.png)


## ***Development Part***
* Implement worker for ASI and SAGE.
* After Go Live, Based on Selection Product Data will be sync on particular portal (ASI, SAGE, OR Both)
* before sync data make entry in Sync Table for e.g 
* `{sync-on:SAGE,no-product-process:0,created:2018-04-15 10-12-50,}`