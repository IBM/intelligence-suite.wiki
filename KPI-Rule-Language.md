##  An example rule
<details>	
<summary>view example...</summary>
<pre><code> 
{
    "name":"kpi-docVolume-kpi-rule",
    "instructions":{
        "dimension":[
            {
                "fieldPath":"eventDetails.transactionType",
                "type":"String"
            }
        ],
        "window":{
            "timeWindows":[
                "day"
            ],
            "fieldPath":"timestampEventOccurred"
        },
        "sendEventsWhenNoData":"yes",
        "reduce":{
            "expression":{
                "operator":"sum",
                "fieldPath":"eventDetails.docVolume",
                "type":"long"
            },
            "output":{
                "resultAlias":"documentVolume",
                "resultType":"long"
            }
        }
    }
}
</pre></code> 
</details>

## Rule structure overview
<details>	
<summary>view structure overview...</summary>
<pre><code> 
{    
    "name":"my KPI rule",
    "instructions":{ // required
        "query": [ // optional
            {
                "basedObjectType": "",  
                "select": [ "field1", "field2", "field3", ... ]
                "from" : "",
                "where" : {
                    "equals": [
                        {
                            "fieldPath": ["field2","string"]
                        },
                        {
                            "valueFrom": ["field1","string"]
                        }
                    ]
                }
            }
        ],
        "map":[ // optional
            {
                "output":{
                    "resultFieldPath":"fieldx",
                    "resultType":"int"
                },
                "expression":{
                    "DIVIDE":[
                        {
                            "MULTIPLY":[
                                {
                                    "SELECT":["field1","int"]
                                },
                                {
                                    "VALUE":[2,"int"]
                                }
                            ]
                        },
                        {
                            "VALUE":[2,"int"]
                        }
                    ]
                }
            }
        ],
        "filter":{ //optional
            "OR":[
                {
                    "AND":[
                        {
                            "EQUALS":[
                                {
                                    "SELECT":["field1","int"]
                                },
                                {
                                    "SELECT":["field2","int"]
                                }
                            ]
                        },
                        {
                            "GREATERTHAN":[
                                {
                                    "SELECT":["field3","int"]
                                },
                                {
                                    "VALUE":[100,"int"]
                                }
                            ]
                        }
                    ]
                },
                {
                    "EQUALS":[
                        {
                            "SELECT":["field4","int"]
                        },
                        {
                            "SELECT":["field5","int"]
                        }
                    ]
                }
            ]
        },
        "dimension":[ // optional
            {
                "fieldPath":"", // all fields about "fieldPath" cannot contain "-".
                "type":""
            }
        ],
        "window":{ // required
            "timeWindows":["HOUR"],
            "fieldPath":"timestampEventOccurred"
        },
	"sendEventsWhenNoData":"yes", // optional
        "reduce":{ // required
            "expression":{
                "operator":"sum",
                "fieldPath":"",
                "type":""
            },
            "output":{
                "resultType":"",
                "resultAlias":""
            }
        }
    }
}
</pre></code> 
</details>

KPI rules contain first-level nodes of **name** and **instructions**. 

| Property                | Description            | Required |
| ----------------------- | ---------------------- | -------- |
| Name                    | the name of KPI rule   | ✔️        |
| Instructions            | operations on the data | ✔️        |

The full rule language is as follows:

Instructions consists of  `map`,  `filter`,  `query`,   `dimension`,  `window`,  `sendEventsWhenNoData`  and  `reduce`. 

### Map (Optional)
Map is a list of operations, which define how to calculate the specified field with given expression. The scope follows:
```
"map": [
    // the first
    {
        // the output field and type
        "output": {  
            "resultFieldPath": "eventDetails.totalValue",
            "resultType": "double"
	       },
	      // how to calculate the output
	      "expression": {   
	          "multiply": [        
	              { 	
                          "select": [
                               "eventDetails.productLines.unitPrice", // field
                               "double"  // type
                          ]
                     },
	             {		
		          "select": [
		      		"eventDetails.productLines.quantity",
		      		"double"
		          ]
	       	     }
	      ]
         }
    },
    // the second
    {	
	...
    }
]
```
Every **map** consists of output and expression.

| Root Level | Second Level    | Description                                                  | Required |
| ---------- | --------------- | ------------------------------------------------------------ | -------- |
| output     | resultFieldPath | The field of calculated result. This value between elements in map is <u>**unique**</u>. | ✔️        |
|            | resultType      | The type of calculated result. The value of it should be **in <u>[int, long, double, float]</u>.** | ✔️        |
| expression | Nested          | It defines how to calculate for output                       |          |

The **expression** supports the multi-level nest. A valid expression looks like:

```
{
   operator:[	// root level
      {
          // second level
          operator: [ operand, operand ]
      },
      {
          // second level
          operator: [ operand, operand ]
      }
   ]
}
```
The **operator** in the root-level of expression should be in the list of 

```
[MULTIPLY, DIVIDE, ADD, SUBTRACT, MOD, MIN, MAX, ABS, SQRT, ROUND]
```

The number of **operand** depends on the concrete operator in the above list. For example, **MULTIPLY** must have two operands, such as a * b, while **ABS** only needs one operand. Wrong operand number will lead to an invalid KPI rule.

The operator in the second-level can support more types,  list following:

```
[MULTIPLY, DIVIDE, ADD, SUBTRACT, MOD, MIN, MAX, ABS, SQRT, ROUND, SELECT, VALUE]
```

The additional operator:  **SELECT** and **VALUE** are the end-operator, which can be defined to mark the end of nesting of **map**.  For example:
```
{
    "MULTIPLY":[
       {
      	   "SELECT":[ "field1", "int"]
       },
       {
      	   "VALUE":[ 2, "int"]
       }
    ]
}
```
The root-level operator is **MULTIPLY**, the first operand is "SELECT field1", which the operator is **SELECT** and the second operand is "set value of 2". So this part means "field1 * 2". 

Let's focus on the structure of end-operand. The **operand** is a <u>array</u> whose size must be 2. The first object is the field name of event schema or the value of number, such as "field1" or 2  in the code above. The second object is the type of the value, which should be in the list of **[int, long, double, float]**.

### Filter (Optional)

It is a nested `JSONObject`,  used for filtering data with given expression. The structure follows:

```
"filter": {		
    // root-level operator
    "or": [		
	{
	    // second-level operator, first operand of root-level
	    "greaterthan": [		
	        {
                   "select": ["eventDetails.totalValue","double"]
                },
	        {
		   "value": [300, "double"]
                }
            ]
	},
	{
	    // second-level operator, second operand of root-level
            "equals": [		
             {
                "select": ["eventDetails.owningOrganization", "string"]
             },
             {
                "value": ["ibm", "string"]
             }
        }
    ]
}
```

It operates like the **expression** mentioned above. The root level operator muse be in:

```
[GREATER_THAN, GREATER_EQUALS, LESS_THAN, LESS_EQUALS, EQUALS,UNEQUALS, OR, AND]
```

And the other level operator can match **SELECT** and **VALUE**. It is almost the same  as expression.

By the way,  when operator matches **EQUALS**, there must be one operand is SELECT. For example:

```
// This is illegal
{		
    "EQUALS":[
        {
            "VALUE":[2,"int"]
        },
        {
            "VALUE":[2,"int"]
        }
    ]
}

// This is legal
{	
    "EQUALS":[
        {
            "SELECT":["field","int"]
        },
        {
            "VALUE":[2,"int"]
        }
    ]
}

// This is legal
{		
    "EQUALS":[
        {
            "SELECT":["field","int"]
        },
        {
            "SELECT":["field2","int"]
        }
    ]
}
```
### Query  (Optional)

In a KPI business rule,  `query` implement the ability to use the result of that query as input into the KPI processing,  in addition to the input events. For example, when you want to do KPI on orderlines, you probably also want info from order to incorporate, then you can use Query to select the field you want.

```
{
    "query":[
        {
            "basedObjectType":"order",
            "select":[
                "sourceId",
                "eventDetails.order",
                "eventDetails.product",
                "eventDetails.quantity",
                "eventDetails.productValue",
                "eventDetails.value"
            ],
            "from":"orderLine",
            "where":{
                "and":[
                    {
                        "equals":[
                            {
                                "fieldPath":[
                                    "eventDetails.order", // based event
                                    "string"
                                ]
                            },
                            {
                                "valueFrom":[
                                    "eventDetails.orderId", // from event
                                    "string"
                                ]
                            }
                        ]
                    },
                    {
                        "greaterthan":[
                            {
                                "fieldPath":[
                                    "eventDetails.quantity",// based event
                                    "integer"
                                ]
                            },
                            {
                                "value":[
                                    5,
                                    "integer"
                                ]
                            }
                        ]
                    }
                ]
            }
        }
    ]
}
```

##### Query structure

| Root level      | Description                                                  | Required |
| --------------- | ------------------------------------------------------------ | -------- |
| basedObjectType | The based event that need its field  as condition to do query.| ✔️        |
| select          | The fields you want query out.                               | ✔️        |
| from            | The event which to be queried.                               | ✔️        |
| where           | Query conditions, it's usage is same as `filter`             | ✔️        |

**Note:**  As shown in demo above, the `fieldPath` means that we will get it's value from the target object, and there are two ways to get the condition value : 
-  `valueFrom ` , it means that we will get the condition value from the basedObjectType event.
- `value` , it means that we will get the condition value directly.

For example, in demo above, the where condition means that there two query conditions, first is that the 'eventDetails.order' in **order event** should equals to the value of 'eventDetails.orderId' in **orderLine event**, and the second condition is that the 'eventDetails.quantity' should greater than 5. 

The other usage of 'where' condition is same as [filter](KPI-Rule-Language#filter-optional) expression.

### Dimension  (Optional)

```
"dimension": [
    {
      "fieldPath": "tenantId",
      "type": "String"
    },
    {
      "fieldPath": "sourceId",
      "type": "String"
    },
    {
      "fieldPath": "objectType",
      "type": "String"
    }
]
```

It is an array, where every element object contains a fieldName and a type.

| Property  | Description                                                  | Required |
| --------- | ------------------------------------------------------------ | -------- |
| fieldPath | The name of dimension field in event.                        | ✔️        |
| type      | The type of value for field in conditionFields object element. | ✔️        |

### Window  (Required)

```
"window": {
	"timeWindows": [
		"day",
		"month",
		"year"
	],
	"fieldPath": "timestampEventOccurred"
}
```

It mainly contains **timeWindows** and **fieldPath**.

| Property    | Description                                 | Required |
| ----------- | ------------------------------------------- | -------- |
| timeWindows | A Array to describe aggregation granularity | ✔️        |
| fieldPath   | The name of dimension field in event schema | ✔️        |

The value of **TimeWindows** should be  in the list of:

```
[SECOND, MINUTE, HOUR, DAY, MONTH, YEAR]
```

These values can be existent at same time and split with `,` ,  such as `day,month`.

### SendEventsWhenNoData (Optional)
The `sendEventsWhenNoData` boolean field will govern whether or not to fire a window-event at the end of the window period if there is NO ingest data that matches the rule within that window.

 The default value for this field will be false and the lack of an event within that window will mean the value is '0' for all dimensions.

The value of `sendEventsWhenNoData` should be in the list of:

```
[yes, no]
```

### Reduce (Required)

```
"reduce": {
    "expression": {
        "operator": "sum",
        "fieldPath": "eventDetails.totalValue",
        "type": "double"
    },
    "output": {
        "resultAlias": "totalValue",
        "resultType": "double"
    }
}
```

| Property   | Nest        | Description                                         | Required |
| ---------- | ----------- | --------------------------------------------------- | -------- |
| expression | operator    | The math opration                                   | ✔️        |
|            | fieldPath   | The name of field which will be calculated in event | ✔️        |
|            | type        | The type of value for 'field'                       | ✔️        |
| output     | resultAlias | The alias of calculated result                      | ✔️        |
|            | resultType  | The type of calculated result                       | ✔️        |

The **operator** must be in list of **<u>[ "COUNT", "COUNT_DISTINCT", "SUM"]</u>**. 

The **type** must be in list of **[int, long, double, float]**. Besides, the **resultType** must be the **<u>same</u>** as the **type**.


# Data Flow of Event to Ingest Service
![data-flow](images/Tutorials/Services/data-flow-new.png)
#### Original Event
The KPI service will retrieve event data from Kafka and aggregate data from the dimension of time. The original data, which has been produced in the upstream service, looks like:
```
{
    "eventCode":"objectUpsertEvent",
    "objectType":"com.ibm.infohub.businessEventModel.flowsummary",
    "infoHubObjectId":"15cfd5a6-9819-11e7-bc43-526af7764f69",
    "sourceId":"com.ibm.infoHub.kpiService",
    "tenantId":"3fed53d0-9817-11e9-bc42-526af7764f64",
    "timestampEventOccurred":"2016-01-01T13:40:16+0000",
    "timestampEventReceived":"2016-06-21T13:40:16+0000",
    "eventDetails":{
        "businessObject":{
            "id":"filter-mathOpt_1",
            "type":"Order",
            "seller":{
                "name":"filter-mathOpt-seller0"
            },
            "buyer":{
                "name":"LENOVO_1"
            },
            "owningOrganization":{
                "name":"1111:RETAIL"
            },
            "billToOrganization":{
                "name":"AIG-9"
            },
            "orderReferenceId":"100013204",
            "lineCount":2,
            "createdDate":"2019-09-27T13:40:16+0000",
            "requestedShipDate":"2019-09-27T13:40:16+0000",
            "requestedDeliveryDate":"2019-09-27T13:40:16+0000",
            "plannedShipDate":"2019-09-27T13:40:16+0000",
            "plannedDeliveryDate":"2019-09-27T13:40:16+0000",
            "lastModifiedDate":"2019-09-27T13:40:16+0000",
            "quantity":-6,
            "quantityUnits":"ea",
            "unitPrice":20.19,
            "unitPriceCurrency":"USD",
            "orderValue":-120.14,
            "orderValueCurrency":"USD",
            "totalAmount":-91.46,
            "totalAmountCurrency":"USD",
            "orderLine":[
                {
                    "id":"ABCD-1",
                    "order":{
                        "id":"filter-mathOpt_1"
                    },
                    "product":{
                        "description":"HMC CR1"
                    },
                    "quantity":1,
                    "quantityUnits":"ea",
                    "productValue":111.1,
                    "value":110,
                    "valueCurrency":"USD",
                    "orderLineNumber":"100",
                    "shipmentCount":1,
                    "createdDate":"2019-09-27T13:40:16+0000",
                    "requestedShipDate":"2019-09-27T13:40:16+0000",
                    "requestedDeliveryDate":"2019-09-27T13:40:16+0000",
                    "plannedShipDate":"2019-09-27T13:40:16+0000",
                    "plannedDeliveryDate":"2019-09-27T13:40:16+0000",
                    "lastModifiedDate":"2019-09-27T13:40:16+0000"
                },
                {
                    "id":"ABCD-2",
                    "order":{
                        "id":"filter-mathOpt_1"
                    },
                    "product":{
                        "description":"HMC CR2"
                    },
                    "quantity":5,
                    "quantityUnits":"ea",
                    "productValue":20.1,
                    "value":100,
                    "valueCurrency":"USD",
                    "orderLineNumber":"100",
                    "shipmentCount":5,
                    "createdDate":"2019-09-27T13:40:16+0000",
                    "requestedShipDate":"2019-09-27T13:40:16+0000",
                    "requestedDeliveryDate":"2019-09-27T13:40:16+0000",
                    "plannedShipDate":"2019-09-27T13:40:16+0000",
                    "plannedDeliveryDate":"2019-09-27T13:40:16+0000",
                    "lastModifiedDate":"2019-09-27T13:40:16+0000"
                }
            ]
        }
    }
}
```
#### Delta Event
KPI service will make a preliminary aggregation **under the KPI rule** in the [demo](KPI-Rule-Language#kpi-rule-demo). By the way, if the KPI rule above defines the time window of "day, month, year", so KPI service will generate three level events, corresponding  to the three time level. A simple delta event with day-level follows:
```
{
    "eventCode":"businessEvent",
    "objectType":"com.ibm.infohub.kpi.service.deltaEvent",
    "sourceId":"com.ibm.infoHub.kpiservice",
    "tenantId":"3fed53d0-9817-11e9-bc42-526af7764f64",
    "timestampEventOccurred":"2019-06-26T13:40:16+0000:00",
    "timestampEventReceived":"2019-08-21 09:33:00",
    "eventDetails":{
        "rule":{
            "id":"kpi-docVolume-kpi-rule",
            "name":"kpi-docVolume-kpi-rule"
        },
        "dimensionValues":[
            {
                "name":"entityType",
                "value":"document"
            },
            {
                "name":"dateKey",
                "value":"2019-06-26"
            }
        ],
        "values":[
            {
		"name":"documentVolume",
              	"value":"27"
            }
        ]
    }
}
```
#### Window Event
we will aggregate the above delta event to generate a longer period event, called Window event. The window events is recorded in ES according to different dimension keys. If we set the "sendDataWhenNoData=yes" in the KPI rule, then we will query out these window events according to the window type of this KPI rule, and then send it out.
* For hour window type, it will execute immediately as the service started. And it will query pre hour window results then send to kafka.
* For day window type, it will execute after a initial delay (to 01:00:00), And then it will execute in a one-day cycle.
* For month and year window type, it will execute the same way as day window type. However, it will only do the real task when it is the first day of that pre month.
or the first day of that pre year.

Note: Currently, if it only has one "tenantId" dimension and the 'sendEventsWhenNoData=yes'', then it will send the empty events for these tenants.
* If current KPI rule not specify the tenant, then it will send empty events for all tenants.
* If current KPI rule specify the tenants, then only sends empty event for these tenants. An demo empty windowEvents looks like:
```
{
    "eventCode":"businessEvent",
    "objectType":"com.ibm.infohub.kpi.service.windowEvent",
    "sourceId":"com.ibm.infoHub.kpiService",
    "tenantId":"4a87c4b2-b38a-4270-85cf-1ea6fb7e9d63",
    "timestampEventOccurred":"2019-10-18T13:00:00",
    "timestampEventReceived":"2019-10-18T14:24:50",
    "eventDetails":{
        "rule":{
            "id":"a67b015e-106c-4336-b30d-eba888888",
            "name":"kpi-count-test-kpi-rule"
        },
        "dimensionValues":[
            {
                "name":"hour",
                "value":"2019-10-18T13"
            }
        ],
        "values":[
            {
                "name":"quantityValue",
                "value":0
            }
        ]
    }
}
```


## Related Topics
   - [CEP (Pattern) rule language](https://github.com/IBM/intelligence-suite/wiki/CEP-Rule-Language)
   - [Derived data rule language](https://github.com/IBM/intelligence-suite/wiki/Derived-Data-Rule-Language)


#### Parent topics:  
  - [Extending and creating custom business rules](https://github.com/IBM/intelligence-suite/wiki/Extending-and-creating-custom-business-rules:-Supply-Chain-Intelligence-Suite)

      Sample rules are provided as starting points. You can extend and customize the samples or create new data processing rules to pinpoint and address custom business needs.


  -  [Solution guide](https://github.com/IBM/intelligence-suite/wiki/)

      An implementation guide for application developers and administrators





