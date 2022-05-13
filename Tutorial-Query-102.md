## Tutorial Overview
As an application developer you often need to retrieve already persisted object data from the Intelligence Suite, for use in your application. In this exercise you will learn how issue a basic businessObjectEvent query to the [GraphQL API](https://developer.ibm.com/apis/catalog/scintellsuite--supply-chain-intelligence-suite/api/API--scintellsuite--data-platform#graphql)  and parse the data for consumption.

## What you will learn
At the end of this tutorial, you will have learned:
* How to write a basic business object event GraphQL query.
* How to call the Intelligence Suite's [graphql data](https://api.ibm.com/infohub/run/graph/na) event warehouse apis to retrieve an already persisted business object events.
* How to parse the returned event for use in your application.

## Pre-reqs
1. If you are new to GraphQL, please complete the [graphql.com tutorials](https://www.graphql.com/tutorials/) until you feel comfortable with GraphQL api basics.
_(Some of these apis will likely have public apis at a later date)_
3. For more information on how to send an [Business Object Event](https://github.com/IBM/intelligence-suite/wiki/Exploring-the-data-model#understanding-the-business-object-events-data-model) to the Intelligence Suite's GraphQL [data API](https://api.ibm.com/infohub/run/graph/na) refer [Tutorial-Ingest-102](Tutorial-Ingest-102)
5. Read through how to add [JWT-Authentication](https://github.com/IBM/intelligence-suite/wiki/APIc-Authentication-and-Authorization) to your http requests to the Intelligence Suite REST and Graph apis, and be sure pass this auth header in each API in this tutorial.  **NOTE:  If you fail to pass this auth header you will get a 401 from the Intelligence Suite APIs.**

## Steps
1. Complete all pre-reqs.
2. Navigate to the [GraphiQL visual editor](https://developer.ibm.com/apis/catalog/scintellsuite--supply-chain-intelligence-suite/api/API--scintellsuite--data-platform#graphql).
3. To send the sample canonical business object to the GraphQL data API refer [Tutorial-Ingest-102](Tutorial-Ingest-102).
```GraphQL
{
  businessObjectEvents(
    simpleFilter: {
      businessObject: { 
        type: Order
      # id: "!!!YOUR OBJECT ID HERE!!!"
      },
      tenantId: "!!!YOUR TENANT ID HERE!!!"
    }, 
    cursorParams: { 
      first: 1  # Maximum number of items to return
    }
  ) {
    totalCount
    pageInfo {
      endCursor
      hasNextPage
    }
    edges {
      cursor
      object {
        eventCode
        infoHubObjectId
        objectType
        tenantId
        timestampEventOccurred
        timestampEventReceived
        eventDetails {
          ... on BusinessObjectEventDetails {
            businessObject {
              id
              type
            }
            eventSource {
              type
              EDI {
                transactionType
                size
              }
            }
          }
        }
      }
    }
  }
}
```

#### 5. Click the run button on the left-top side of the editor. This will run the query and retrieve the business object events already stored for this tenant, id and type. 
![Query for rule results](https://user-images.githubusercontent.com/101208896/168306226-0c2d9a97-638a-4e4b-8b69-29bd949f9f6f.png)

The response shows the following result on the right side of the editor:
```JSON
{
  "data": {
    "businessObjectEvents": {
      "totalCount": 29,
      "pageInfo": {
        "endCursor": "MGV5UnkyNEJ1U2VUaWFVM2VMRWM=",
        "hasNextPage": true
      },
      "edges": [
        {
          "cursor": "MGV5UnkyNEJ1U2VUaWFVM2VMRWM=",
          "object": {
            "eventCode": "objectUpsertEvent",
            "infoHubObjectId": "372c9cdb-1077-464e-9132-b29fa25544d2",
            "objectType": "com.ibm.infohub.businessEventModel.order",
            "tenantId": "e2_aRj_3np92C2Tl9uWIyh0vQP8N8",
            "timestampEventOccurred": "2019-12-03T11:42:18.272Z",
            "timestampEventReceived": "2019-12-03T11:42:18.272Z",
            "eventDetails": {
              "businessObject": {
                "id": "372c9cdb-1077-464e-9132-b29fa25544d2",
                "type": "Order"
              },
              "eventSource": null
            }
          }
        }
      ]
    }
  }
}
```
_**Note:**_ this is a live system.  The exact response you see may vary from the above screenshot as new events are constantly being fired.

6. You can modify the criteria and/or the attributes to return and re-run the query as many times as you like. Additional details about how to build a valid query is in [this wiki page](Query-for-business-events-for-KPI#demo).



------

## Related topics
 - [Onboarding your data](https://github.com/IBM/intelligence-suite/wiki/Onboarding-your-data)
   Load and manage your IBM Intelligence Suite data by understanding the data model and how to upload your own data into the system.

#### Parent topic:  
  -  [Solution Guide](https://github.com/IBM/intelligence-suite/wiki)