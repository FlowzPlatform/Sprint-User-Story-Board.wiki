

## **Tag Management**

Distributor should be able to add his tag on product data 

## ***Flow diagram for Product Sync***
![Flow Diagram](https://res.cloudinary.com/flowz/raw/upload/v1523946702/product-doc/Tag_Management.png)

## ***Development Part***
* Implement ASI worker and SAGE worker.
* After Go Live, Based on Selection Product Data will be sync on particular portal (ASI, SAGE, OR Both)
* before sync data make entry in Sync Table. for e.g `{sync-on:SAGE,no-product-process:0,created:2018-04-15 10-12-50}`
* Enter data in job-queue with Sync id in particular job (SageSyncJobQueue or AsiSyncJobQueue)
  for e.g `{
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
        "vid": "599140556c71d1001c020729",
        "fullname": "aakron"
      }
    }
  ]
}`
 
**worker Part**
* worker will get data base on job-Queue Data
* it will fetch product data based on VID.
* data will be sync with batch wise for e.g. 10-10 records
* one by one data will be sync.
* if record not available on SAGE or ASI new record will be insert otherwise update record.
* SAGE or ASI platform product available and that record not available in PDM. this record should be deleted or disable from SAGE or ASI
* update data sync progress in sync table so we will display progress of sync data
