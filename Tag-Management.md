## **Tag Management**

Distributor should be able to add his tag on product data 

## ***Flow diagram for Product Sync***
![Flow Diagram](https://res.cloudinary.com/flowz/raw/upload/v1523946702/product-doc/Tag_Management.png)

## ***Development Part***
* Make simple search page for select product.
* Provide text-box for adding Tag for e.g. https://tucci.me/vue-input-tag/
* when user submit data it will stored in Rethink-DB collection
* Submitted Data Id will be set as Data in Job-Queue (Queue Name : ProductTagQueue )  


## ***Worker Part***
* Read data from Job-queue "ProductTagQueue"
* make request and submit data to Elastic-Search bulk API like as below
```
POST /pdm/dist_product/_bulk
{ "index": { "_id": 101,"_type":"dist_product" , "parent": "101" }}
{ "tags": ["New Arrival"],"distId": 1002}
{ "index": { "_id": 102,"_type":"dist_product", "parent": "102" }}
{ "tags": ["New Arrival"],"distId": 1002}
```
* Here parent is original product id and don't forgot add to distributor id in child data

* Elastic Search storing data like as below 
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
