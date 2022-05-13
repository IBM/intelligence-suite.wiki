## Tutorial Overview
As an application developer, you may need to send data to the Intelligence Suite for persistence and/or processing. In this exercise, you will invoke the GraphQL ingest API to send an [Business Object Event](https://github.com/IBM/intelligence-suite/wiki/Exploring-the-data-model#understanding-the-business-object-events-data-model).

## What you will learn
At the end of this tutorial, you will have learned:
* How to send a [Business Object Event](https://github.com/IBM/intelligence-suite/wiki/Exploring-the-data-model#understanding-the-business-object-events-data-model) to the GraphQL [data API](https://developer.ibm.com/apis/catalog/scintellsuite--supply-chain-intelligence-suite/api/API--scintellsuite--data-platform#graphql).

## Pre-reqs

* Familiarize yourself with the [data model](https://github.com/IBM/intelligence-suite/wiki/Exploring-the-data-model) and sample data.
* Read through how to add [JWT-Authentication](https://github.com/IBM/intelligence-suite/wiki/APIc-Authentication-and-Authorization) to your http requests to the Intelligence Suite REST and Graph apis, and be sure pass this auth header in each API in this tutorial.  **NOTE:  If you fail to pass this auth header you will get a 401 from the Intelligence Suite APIs.**

## Steps
#### 1. Perform all prerequisite tasks. 
#### 2. Get familiar with the data model.
If not already familar with the [data model](https://github.com/IBM/intelligence-suite/wiki/Exploring-the-data-model) structure, browse the schema to help you understand what the data format should be.  You can use the following sample data in the instructions below:

```
{
  "eventCode": "objectUpsertEvent",
  "type": "Order",
  "tentantId": "e2_aRj_3np92C2Tl9uWIyh0vQP8N8",
  "timestampEventOccurred": "2019-08-29T09:08:39.489Z",
  "sourceId": "com.demo.transform101",
  "eventDetails": {
    "eventSource": {
      "EDI": {
        "transactionType": "850"
      },
      "type": "EDI"
    },
    "businessObject": {
      "orderStatus": "NEW",
      "createdDate": "2019-08-29T09:08:39.489Z",
      "orderIdentifier": "PO\u0026random",
      "orderValueCurrency": "USD",
      "totalValue": "128.54",
      "quantity": "26",
      "lineCount": "1",
      "sourceLink": "com.demo.transform"
    }
  }
}
```

#### 3. Navigate to the [GraphiQL visual editor](https://developer.ibm.com/apis/catalog/scintellsuite--supply-chain-intelligence-suite/api/API--scintellsuite--data-platform#graphql).
A visual GraphiQL IDE will appear on the screen.

#### 4. Send the sample canonical business object to the GraphQL ingest API.

In the left column pane of the GraphiQL Web Interface, enter the following mutation snippet (in canonical form) for an Object Upsert and then run it. 

NOTE: Fill in the tenantId you created in the Tenant101 tutorial in place of the sample tenantId below.

```
mutation {
  upsertOrder(orderEvent:{
    tenantId:"{{YOUR TENANT ID HERE}}"
    timestampEventOccurred:"2019-12-30T10:04:54.313Z"
    eventDetails:{
      businessObject:{
    	createdDate: "2019-09-10T09:28:44.025+0800"
        lastModifiedDate:"2019-09-10T09:28:44.025+0800"
        lineCount:10
        orderStatus:"NEW"
        orderValueCurrency:"USD"
        plannedDeliveryDate:"2019-09-15T09:28:44.025+0800"
        plannedShipDate:"2019-09-15T09:28:44.025+0800"
        quantity:26
        quantityUnits:"10"
        requestedDeliveryDate:"2019-09-15T09:28:44.025+0800"
        requestedShipDate:"2019-09-15T09:28:44.025+0800"
        sourceLink:"com.ibm.bti"
        globalIdentifiers:{
          name:"new-global-identifier"
      	  value:"global-identifier-01"
        }
      }
     eventSource:{
            type:"EDI"
            EDI:{
              size:100
              transactionType:"820"
            }
      }
    }
  })
}
```

<img width="888" alt="image" src="https://user-images.githubusercontent.com/101208896/168339930-83c6499e-4c30-4397-8bcc-fcb995e48797.png">

<details>
  <summary>NOTE: Your Canonical Data can also be ingested to the GraphQL data API endpoint using Postman or cURL as shown below.(click to expand)</summary>  

  * **Via Postman** Create a new Request with the following details.<br><br>
     Request Endpoint
     ```
     https://api.ibm.com/infohub/run/graph/na
     ```
     Request Type/Method
     ```
     POST
     ```
     Request Header
     ```
     Content-Type:application/graphql
     ```
     Request Body - raw
     ```
    mutation {
    upsertOrder(orderEvent:{
     tenantId:"{{YOUR TENANT ID HERE}}"
     timestampEventOccurred:"2019-12-30T10:04:54.313Z"
     eventDetails:{
       businessObject:{
         createdDate: "2019-09-10T09:28:44.025+0800"
         lastModifiedDate:"2019-09-10T09:28:44.025+0800"
         lineCount:10
         orderStatus:"NEW"
         orderValueCurrency:"USD"
         plannedDeliveryDate:"2019-09-15T09:28:44.025+0800"
         plannedShipDate:"2019-09-15T09:28:44.025+0800"
         quantity:26
         quantityUnits:"10"
         requestedDeliveryDate:"2019-09-15T09:28:44.025+0800"
         requestedShipDate:"2019-09-15T09:28:44.025+0800"
         sourceLink:"com.ibm.bti"
         globalIdentifiers:{
          name:"new-global-identifier"
      	  value:"global-identifier-01"
        }
       }
      eventSource:{
            type:"EDI"
            EDI:{
              size:100
              transactionType:"820"
            }
      }
    }})}
    ```


  

 * **Via cURL** Execute the following cURL request. <br>
     ```
     curl -X POST --insecure 'https://api.ibm.com/infohub/run/graph/na' \
     -H 'Content-Type:application/graphql' \
     -H 'Authorization: Bearer {{JWT token}}' \
     -d 'mutation {
     upsertOrder(orderEvent:{
    tenantId:"{{YOUR TENANT ID HERE}}"
    timestampEventOccurred:"2019-12-30T10:04:54.313Z"
    eventDetails:{
      businessObject:{
        createdDate: "2019-09-10T09:28:44.025+0800"
        lastModifiedDate:"2019-09-10T09:28:44.025+0800"
        lineCount:10
        orderStatus:"NEW"
        orderValueCurrency:"USD"
        plannedDeliveryDate:"2019-09-15T09:28:44.025+0800"
        plannedShipDate:"2019-09-15T09:28:44.025+0800"
        quantity:26
        quantityUnits:"10"
        requestedDeliveryDate:"2019-09-15T09:28:44.025+0800"
        requestedShipDate:"2019-09-15T09:28:44.025+0800"
        sourceLink:"com.ibm.bti"
        globalIdentifiers:{
          name:"new-global-identifier"
      	  value:"global-identifier-01"
        }
      }
     eventSource:{
            type:"EDI"
            EDI:{
              size:100
              transactionType:"820"
            }
      }
    }})}'
     ```
     
    ![image](https://user-images.githubusercontent.com/101208896/168340313-90a9865b-a175-4cb0-8353-47c821997fbb.png)


</details>

#### 5. Verify that your events were ingested by querying for them using the GraphiQL data api:
[Tutorial-Query-102](Tutorial-Query-102) 
 
NOTE: the id returned by the call to the mutation is the *event's* id, not the order's id.  When you query for the object in the Query 102 tutorial you may want to remove the businessObject simpleFilter so that you can easily find all your events, and then use that to find your order's id.




------

## Related topics
 - [Onboarding your data](https://github.com/IBM/intelligence-suite/wiki/Onboarding-your-data)
   Load and manage your IBM Intelligence Suite data by understanding the data model and how to upload your own data into the system.

#### Parent topic:  
  -  [Solution Guide](https://github.com/IBM/intelligence-suite/wiki)
