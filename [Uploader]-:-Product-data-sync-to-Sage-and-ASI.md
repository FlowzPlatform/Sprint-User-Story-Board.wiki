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
* `{sync-on:SAGE,no-product-process:0,created:2018-04-15 10-12-50}`
* Enter data in job-queue with Sync id in particular job (SAGE-sync-queue or ASI-sync-queue)
   
* for e.g `{
  "connection" : {
  "host":"localhost",
    "port": 28015,
    "db": "FlowzDBETL"
  },
  "queue" : {
    "name": "SageSyncJobQueue",
    "masterInterval": 10000,
  "changeFeed": true,
  "concurrency": 1,
  "removeFinishedJobs": true
  },
  "options":{
    "timeout": 100000,
    "retryMax": 3,
    "retryDelay": 100
  },
  "jobs" : [
    {
      "SyncId":"3722194f-e2ae-4948-bd00-b97e1b55458e",
      "userdetails":{
        "id": "599140556c71d1001c020729",
        "company": "aakron",
        "fullname": "aakron",
        "emailId": "aakron@gmail.com",
        "password": "$2a$04$MdFwMXNjILyiJE0GorFp7u/j844M/mZaY061i4aGBUN/2fvzOMQpu"
      }
    }
  ]
}` 