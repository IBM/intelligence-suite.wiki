From time to time you may find the need to purge portions of your data from your organization.  Perhaps you found some bad data that you want to clean up or maybe the data is just old and you no longer need in the system.  Below you will find steps on how to use the bulk delete APIs to safely delete the data you want to purge, while leaving the rest of the data intact.  



## Create a bulk delete job for your query

1. Prerequisite: Before you start the process of deleting data, you must first prepare a query to find the data you want to delete.  For more information on writing queries see [Querying data in your organization](querying-data-in-your-organization).  For the rest of these instructions we will using the following example query for context:


```
{
  businessObjects(
    simpleFilter: {
      tenantId: "xxxxxx-xxxx-xxxx-x-058db5b0xxxx", 
      type: Order
    }, 
    hint:{
      viewId: "graph"
    }
   advancedFilter: {
     CONTAINS: [
       { SELECT: "globalIdentifiers.value" type: STRING}
       { VALUE: "INBOUND" type: STRING}
     ]
   }
    cursorParams: {first: 50}) {
    totalCount
    edges {
      object {
        id
        ... on Order {
          type
          orderIdentifier
          globalIdentifiers {
            name
            value
          }
        }
      }
    }
  }
}
```

2. Using [GraphiQL](https://github.com/IBM/intelligence-suite-data-platform/wiki/GraphiQL-interface-options) perform a mutation on `prepareForDeleteBusinessObjects` with the `simpleFilter` and `advancedFilter` from your prototype query. This will return a batchId (aka job id). Take note of this, you will need it subsequent steps. 

```
mutation
{
    prepareForDeleteBusinessObjects(
        simpleFilter:
    {
        tenantId: "xxxxxx-xxxx-xxxx-x-058db5b0xxxx",
        type: Order
    },
        advancedFilter:
    {
        CONTAINS: [
            {
                SELECT: "globalIdentifiers.value" type: STRING
            }
            {
                VALUE: "INBOUND" type: STRING
            }
        ]
    }
    )
    {
        batchId
    }
}
```

## Validate the bulk delete job

Using [GraphiQL](https://github.com/IBM/intelligence-suite-data-platform/wiki/GraphiQL-interface-options), validate that the delete job you just created finds only the data you want deleted.  If you see additional objects returned then you need to refine your query criteria more and create a new job.

```
{
  queryPrepareForDeleteBusinessObjects
   (
      batchId: "f36fddec-xxxx-xxxx-xxxx-1f39ce6664ac"
    )
   {
      totalCount
      edges {
        object {
         id
         __typename
         ... on Order {
         type
         globalIdentifiers {
            name
            value
         }
         }
      }
   }
}
}
```

## Execute the bulk delete job

Once you have fully inspected the data returned by the job and are satisfied it only includes data you want deleted, you can request that the bulk delete job be executed.

POST your batchID to the following endpoint:

```https://api.ibm.com/infohub/run/metadata/api/v1/na/bulkdeletebatch/execute/<<batchId>>```

Once executed you can monitor the status of the job using the [SCIS Job Manager](https://www.supply-chain.ibm.com/supply-chain-intelligence/datamanager/jobmanager/list)

<img width="1534" alt="image" src="https://user-images.githubusercontent.com/101208896/166301287-bcc0b7ca-6c32-4022-ab58-1ad1d7115a39.png">





---------


## Related Topics

   - [Recommended: Loading data by using CSV files](https://github.com/IBM/intelligence-suite/wiki/Loading-data-by-using-CSV-files)
It is recommended that you use a flat file simple canonical CSV format for your data loads, so that your data is easy to build, consume, and initially load. CSV files are the recommended method because they can be used to efficiently set up demo data, daily data integration, and automated data loads for production data.

   - [Exploring the data model](https://github.com/IBM/intelligence-suite/wiki/Exploring-the-data-model)
The data model demonstrates the relationships between the data objects used by the Intelligence Suite. The data that you load is used to populate the Control Tower dashboards and details pages.

  - [Data Import 101 Tutorial](https://github.com/IBM/intelligence-suite-data-platform/wiki/Tutorial-Data-Import-101)

      Learn to import bulk data by creating import rules and by uploading object files to IBM Cloud Object Storage.

  - [Data Import 102 Tutorial](https://github.com/IBM/intelligence-suite-data-platform/wiki/Tutorial-Data-Import-102)

      Learn to import bulk CSV data by creating import rules with transform and by uploading CSV object files to IBM Cloud Object Storage.

#### Parent topic:  
  -  [Onboarding your data](https://github.com/IBM/intelligence-suite/wiki/Onboarding-your-data)

