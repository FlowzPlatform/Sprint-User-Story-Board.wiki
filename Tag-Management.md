## **Tag Management**

Distributor should be able to add his tag on product data 

## ***Flow diagram for Product Sync***
![Flow Diagram](https://res.cloudinary.com/flowz/raw/upload/v1523946702/product-doc/Tag_Management.png)

## ***Development Part***
* Make simple search page for select product.
* Provide text-box for adding Tag for e.g. https://tucci.me/vue-input-tag/
* when user submit data it will stored in Elastic-search as child Doc
* example of storing data like as below 
``` 
Supplier Product Document
	{
            "_index": "pdm",
            "_type": "product",
            "_id": "101",
            "_source": {
               "product_name": "Leatherette Tumbler",
               "linename": "Sweda",
               "price": 30,
               "supplier_id": 11,
            }
         }
Distributor Product Document
	{
            "_index": "pdm",
            "_type": "dist_product",
            "_id": "101",
            "_parent": "101",
            "_source": {
               "linename": "Greco",
               "distId": 1002,
               "price": 11,
               "tags": ["New Arrival"]
            }
         }
```
