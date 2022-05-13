## Tutorial Overview
As an application developer you often need to retrieve already persisted event data from the Intelligence Suite, for use in your application.  For example, you might have registered a [KPI Rule](https://github.com/IBM/intelligence-suite/wiki/Extending-and-creating-custom-business-rules#key-performance-indicator-kpi-rules) and then later want to query for the KPI metric events, so that you can show them on your dashboard.  In this exercise you will learn how issue a variety of basic queries to fetch [business rule events](https://github.com/IBM/intelligence-suite/wiki/Exploring-the-data-model#understanding-the-business-rule-events-data-model) from the Intelligence Suite's GraphQl APIs.

## What you will learn
At the end of this tutorial, you will have learned:
* How to write a basic graphql query.
* How to the Intelligence Suite's [query services](https://github.com/IBM/intelligence-suite/wiki/Querying-data-in-your-organization)  to retrieve an already persisted business event.

* How to parse the returned event for use in your application.

## Pre-reqs
1. If you are new to graphql, please complete the [graphql.com tutorials](https://www.graphql.com/tutorials/) until you feel comfortable with graphql api basics.
1. Read through how to add [JWT-Authentication](https://github.com/IBM/intelligence-suite/wiki/APIc-Authentication-and-Authorization) to your http requests to the Intelligence Suite's REST and Graph apis, and be sure pass this auth header in each API in this tutorial.  **NOTE:  If you fail to pass this auth header you will get a 401 from the Intelligence Suite APIs.**

## Steps
#### 1. Complete all pre-reqs.
#### 2. Navigate to the [GraphiQL visual editor](https://developer.ibm.com/apis/catalog/scintellsuite--supply-chain-intelligence-suite/api/API--scintellsuite--data-platform#graphql).
#### 3. Input the following sample query into the left side of the editor.  If you have a sample rule id from another tutorial, replace the id below with your other rule's id:
```
query{ 
  businessRuleEvents(
    simpleFilter: {
      rule: {
        id: "4cb28d31-4ebc-476c-8460-c79ecd8bbc12"
      }
    },
    cursorParams: {
      first: 1 #Maximum number of items to return
    }
  ){
    totalCount
    pageInfo {
      endCursor
      hasNextPage
    }
    edges {
      cursor
      object {
        eventCode
        timestampEventOccurred
        timestampEventReceived
        
      }
    }
  }
}
  
```
#### 4. Click the run button on the left-top side of the editor. This will run the query and retrieve the business events already stored for this rule. 
![image](https://user-images.githubusercontent.com/101208896/168311318-cc2a9f87-263b-44fd-a1ea-14ebe72ee694.png)

The response shows the following result on the right side of the editor:
```
{
  "data": {
    "businessRuleEvents": {
      "totalCount": 39,
      "pageInfo": {
        "endCursor": "NGNiMjhkMzEtNGViYy00NzZjLTg0NjAtYzc5ZWNkOGJiYzEyX2V2ZW50ZGV0YWlscy5ldmVudHNvdXJjZS50cmFuc2FjdGlvbnR5cGVfODIwLHRlbmFudGlkXzNlMzc0NDJkLTIyNjUtNDg3ZC1hNTJmLTVlYWQxMTg5M2IxYSxtaW51dGVfMjAwOS0wOC0zMHQxODo0MF8=",
        "hasNextPage": true
      },
      "edges": [
        {
          "cursor": "NGNiMjhkMzEtNGViYy00NzZjLTg0NjAtYzc5ZWNkOGJiYzEyX2V2ZW50ZGV0YWlscy5ldmVudHNvdXJjZS50cmFuc2FjdGlvbnR5cGVfODIwLHRlbmFudGlkXzNlMzc0NDJkLTIyNjUtNDg3ZC1hNTJmLTVlYWQxMTg5M2IxYSxtaW51dGVfMjAwOS0wOC0zMHQxODo0MF8=",
          "object": {
            "eventCode": "businessEvent",
            "timestampEventOccurred": "2009-08-30T18:40:16+0000",
            "timestampEventReceived": "2019-12-05T12:07:00"
          }
        }
      ]
    }
  }
}
```
_NOTE: this is a live system.  The exact response you see may vary from the above screenshot as new events are constantly being fired._

#### 5. You can modify the criteria and/or the attributes to return and re-run the query as many times as you like. Additional details about how to build a valid query is in [this wiki page](Query-for-business-events-for-KPI#demo).
#### 6. Extract the metric from the returned json and use as needed.


------

## Related topics
 - [Onboarding your data](https://github.com/IBM/intelligence-suite/wiki/Onboarding-your-data)
   Load and manage your IBM Intelligence Suite data by understanding the data model and how to upload your own data into the system.

#### Parent topic:  
  -  [Solution Guide](https://github.com/IBM/intelligence-suite/wiki)