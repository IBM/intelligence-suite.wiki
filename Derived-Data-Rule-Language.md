##  An example rule
<details>	
<summary>view example...</summary>
<pre><code> 
{
    "name":"my DD rule", // required; unique in tenant
    "ruleType": "derived", // required
    "isGloballyVisible": false, // optional;  default=false
    "createdAt": "2020-12-11T12:01:48Z",  // generated; readonly
    "updatedBy": "fe820f40-35ae-4c92-a09b-62c35bbec155", // generated; readonly
    "tenantId": "1aaeef92-7eca-47ea-9545-d9b3a6c27416", // optional; default=global
    "ruleId": "40950af9-1f6b-46c2-ac32-7cbec25464b1",  // generated; readonly
    "version": 1.0, // generated; readonly
    "updatedAt": "2020-12-11T12:01:48Z", // generated; readonly
    "status": { // generated; readonly
        "code": "live",
        "details": "Version 1.0 of this rule is live and processing"
    },
    "fieldsSetByRule":[   // generated; readonly
        {
            "fieldName":"",
            "fieldType":""
        },
        {
            "fieldName":"",
            "fieldType":""
        },
        ...
    ], 
    "objectTypeSetByRule": "Issue",   // generated; readonly
    "instructions":{ // required
     "enableCollapse": true, // optional; default=false
     "throttling": { // optional 
            "window": "15.minutes",
            "enabled": "false"
        },
     "ifEvent": { // required
           "AND": [ // root-level
                    {
                        "EQUALS": [
                            {
                                "SELECT": "",
                                "TYPE": "String"
                            },
                            {
                                "VALUE": "",
                                "TYPE": "String"
                            }
                        ]
                    },
                    {
                        "OR": [
                            {
                                "EXISTS": [
                                    {
                                        "SELECT": "",
                                        "TYPE": "String"
                                    }
                                ]
                            },
                            {
                                "EXISTS": [
                                    {
                                        "SELECT": "",
                                        "TYPE": "String"
                                    }
                                ]
                            }
                        ]
                    }
                ]
        },
    "sendObjectUpsertEvents": { // required
            "objects": {// required
                "id": { // required
                    "select": ""
                },
                "type": { // required
                    "select": ""
                }
            },
            "map": [ // required               
                {                 
                    "sequence": "1",
                    "expression":{ // required
                        "QUERY": {// optional
			    "hint": "objectwarehouse-adhoc", // required
                            "advancedFilter": {  // optional
                                "AND": [
                                    {
                                        "EQUALS": [
                                            {
                                                "FIELD": "",  // optional
                                                "TYPE": "" // required
                                            },
                                            {
                                                "TYPE": "",
                                                "SELECT": ""
                                            }
                                        ]
                                    },
                                    {
                                        "EQUALS": [
                                            {
                                                "FIELD": "",
                                                "TYPE": "String"
                                            },
                                            {
                                                "VALUE": "",  // optional
                                                "TYPE": "String"
                                            }
                                        ]
                                    }
                                ]
                            },
                            "reduce": { // optional
                                "expression": { // required
                                    "fieldPath": "",
                                    "operator": "SUM"
                                },
                                "output_local": { // required
                                    "resultAlias": ""
                                }
                            }
                          }
                    }
                },
                {
                    "sequence": 2, // required
                    "nestedUpserts": { // optional
                        "nestedPath": "<fieldPath>", // required
                        "objects": {
                            "localIdentifiers": {
                                "SELECT": "localIdentifiers"
                            }
                        },
                        "map": [ // required
                            {
                                "sequence": 1,
                                "expression": {
                                    "QUERY": {
                                        "hint": "orderflow",
                                        "output_local": {
                                            "fields": [
                                            ...
                                            ],
                                            "resultAlias": "<name of the output>"
                                        }
                                    }
                                }
                            },
                            {
                                "sequence": 2,
                                "output": {
                                    "resultFieldPath": "<field or fieldPath>",
                                    "resultType": "String"
                                },
                                "if": {// optional
                                    "AND": [
                                             {
                                                "EQUALS": [
                                                   {
                                                     "SELECT_LOCAL": "<field or fieldPath>",
                                                     "TYPE": "String"
                                                   },
                                                   {
                                                      "VALUE": "value",
                                                      "TYPE": "String"
                                                   }
                                                ]
                                             },
                                             {
                                                "GREATER_THAN": [
                                                 {
                                                    "SELECT_LOCAL": "",
                                                    "TYPE": "float"
                                                 },
                                                 {
                                                    "VALUE": 0,
                                                    "TYPE": "float"
                                                 }
                                              ]
                                           }
                                      ]
                                 },
                                "expression": {
                                    "value": "value",
                                    "type": "String"
                                },
                                "breakOnMatch": true // optional
                            },
                            {
                                "sequence": 3,
                                "output": {
                                    "resultFieldPath": "",
                                    "resultType": "String"
                                },
                                "expression": {
                                    "minus": [ // optional
                                        {
                                            "SELECT_LOCAL": "",
                                            "TYPE": "Date"
                                        },
                                        {
                                            "SELECT_LOCAL": "",
                                            "TYPE": "float"
                                        }
                                    ]
                                }
                            }
                        ]
                    }
                }
          ]
    }   
}    
</code></pre>
</details>


##  isGloballyVisible
Optional boolean value that indicates whether this rule filter events by tenantId. Default is false.

##  fieldsSetByRule

Array of json objects and each object contains the `fieldName` and `fieldType`. 

Generated by the suite, the array is collected from `output` which in the top level of each map section.

## objectTypeSetByRule

A String indicating the object type that the DD rule will upsert, generated by the suite.

##  Rule instructions documentation

```
"instructions: {
```
## enableCollapse

Optional boolean value that specifies whether this rule needs to merge the related events with same business object ID in the same batch into one output event, which also can improve performance. Default is false.


## throttling

Optional time window specifying the interval to trigger derived data rule. By default, Derived Data rule is 
triggered by event. But after enabling time window, the rule will be triggered by interval and the events in 
different intervals will be processed in batches, which also can improve performance.

```
    "throttling": { 
```
### window

Required string value specifying timer. The format must be `integer.timeUnit`, e.g. `"1.minute"`,`"15.minutes"`,`"2.m"`. Time unit must be in`[second, minute, hour, day]` 
or `["s","m","h","d"]`. Take `"window" : "15.minutes"` as an example, it means that this rule will be triggered
at :15, :30, :45 and :00 every hour.

```
 	    "window":
```
### enabled

Required boolean specifying whether to enable throttling. Default is false.

```
	    "enabled":
}
```
## ifEvent
Required initial event specifying filter conditions. The **operator** should be in the list of
`[EXISTS, GREATER_THAN, GREATER_EQUALS, LESS_THAN, LESS_EQUALS, EQUALS, UNEQUALS, OR, AND, POINTS_IN_CIRCLES, REFERENCED_BY]`

Required string specifying one from **SELECT** and **VALUE** in every operand and must indicate **TYPE** for the field you want to select or value you specified.

**TYPE**, **SELECT** and **VALUE** are case insensitive.

**SELECT**  allowing field and field path.

```
	"ifEvent": {
		operator:[
			{
				operator: [ operand, operand ]
			},
			{
				operator: [ operand, operand ]
			}
		]
	}					
```
## sendObjectUpsertEvents
Required object for processing and sending result.
```
	"sendObjectUpsertEvents": {
```
### objects

Required object specifying the fields you want to get from initial event. 

Only allow to specify fields `"id"` and `"type"` in `sendObjectUpsertEvents.object`. 


```
	    "objects": {
```
#### id

Required object specifying the event id.
 
```   	      
  	        "id": {
```	     	
##### select
Required string specifying field path of event, allow to separate by dot, e.g.`"select": "a.b.c"`

```
	           	"select": ""
			}
```
#### type
Required string specifying the event type.
 
```   	      
  	        "type": {
```	     	
##### select

Required string specifying the field path of event, the format is same as above **id** [select](../wiki/Derived-Data-Rule-Language#select)


```
	           	 "select": ""
		         }
		     }
``` 

### map
Required array specifying how to process events to get derived data. It also supports `nestedUpserts` to handle the event with multiple line level events. 

Allowing these fields in every map element.

|Property  |Type|Required |
| --------- |--------  |-------- |
| sequence  | string |✔️        |      
| expression| string |✔️        |
| nestedUpserts|object |        |
| if        | object|         |
| output    | object |         |
| breakOnMatch|string |        |


```
	    "map":[
		   {
```

#### sequence
Required string specifying a number to every element of map array. And will execute statement blocks in ascending order according to the specified sequence number.

```      
		   "sequence": ""
```	

#### output
Optional object specifying where you want to output result, allows field path format like `a.b.c` or array `a[name=globalIdentifiersTest].b`
```
                               "output": {                                    
```
##### resultFieldPath
Required String supports output object or array.
Object needs to specify the path,such as `a.b.c`.
Array needs to specify the array path,such as `a[name=nameValue].b`.When the output is an array, an element in the array will be located according to the name, so the name should be unique in the array.
```                                                       
                        "resultFieldPath": "a.b.c", //object
                        "resultFieldPath":"globalIdentifiers[name=globalIdentifiersTest].value", //array
```


##### resultType
Required string specifying output data type.The value of it should be in [int, long, double, float,String,Date,boolean,Object,Array].
```
                        "resultType":"string"
```
										
#### expression
Required object expression allowing `QUERY` , `CONCATENATE`, math `operator` and specifying `VALUE` directly.

The math **operator** in the root-level should be in the list of
`[MULTIPLY, DIVIDE, ADD, SUBTRACT, MOD, MIN, MAX, ABS, SQRT, ROUND]`.

The **operator** in the second-level supports more types, as below list
`[MULTIPLY, DIVIDE, ADD, SUBTRACT, MOD, MIN, MAX, ABS, SQRT, ROUND, SELECT, SELECT_LOCAL, VALUE]`.

NOTE:
**SELECT_LOCAL** this type of operator is used to query the fields that are saved in temporary file,
e.g. the fields that are saved in cache after executing `expression.QUERY.output_local`.

```   
                   "expression": {
```

##### CONCATENATE

```
"expression":{
                        "CONCATENATE":[ // optional
                            {
                                "SELECT":"timestampEventRecieved",
                                "TYPE":"String",
                                "ORDER": 1
                            },
                            {
                                "SELECT_LOCAL":"lineCountsByShipmentStatus.FULLY_SHIPPED",
                                "TYPE":"String",
                                "ORDER": 2
                            },
                            {
                                "VALUE":"ddRuleTestId12345666",
                                "TYPE":"String",
                                "ORDER": 3
                            }
                        ]
                    }
```
Optional `CONCATENATE` array that can support one or more elements. Each element in the array supports `select`, `select_local`,`value`. `CONCATENATE` will concatenate the calculation results of each element in the order of the array as the calculation result of expression.

##### QUERY

Optional object query from the specified index.

```
                       "QUERY": {				        
```
###### hint

Required string specifying which index you what to query.
                                               
```
		          "hint":""
```

###### advancedFilter  

Optional object specifying query conditions to filter event from specified index, the definition of
**advancedFilter** here is same as GraphQL `advancedFilter` query. The `operator` should be in the list of
`[CONTAINS, CONTAINS_ANY, EXISTS, GREATER_THAN, GREATER_EQUALS, LESS_THAN, LESS_EQUALS, EQUALS, EQUALS_ANY, UNEQUALS, NOT, OR, AND, POINTS_IN_CIRCLES, REFERENCED_BY]`

Required string specifying one from **FIELD**, **SELECT** and **VALUE** in every operand and must indicate **TYPE** for the field you want to select or value you specified.

```
                           "advancedFilter": {
                                  operator:[
			           {
				     operator: [ operand, operand ]
			           },
			           {
				    operator: [ operand, operand ]
			           }
		                ]
			      }
```                              
###### reduce

Optional object to get derived data via math **operator**, support to save calculation result to a temporary file or send to consume directly.

```
                           "reduce": {			        
```
###### expression

Required object expression allowing math operator in it.    

```      	   		  	      
	                        "expression": {       
```
###### fieldPath

Required string specifying a field path in the event. Format is same as above field path definition,

e.g. "a.b.c".

If you want to do aggregation on name value pairs, you should follow following format.
```
"a.b[name=some-value].value"
```
For example, there are following name value pairs in orderLines and you want to do aggregation on the value of the name value pairs.
```
{
    "values": [
        {
            "name": "amount",
            "value": 111
        }
    ],
    ....
}
```
The fieldPath should be like following.
```
"orderLines.values[name=amount].value"
```
```
 	                             "fieldPath": ""
```    
###### operator

Required string specifying the math operator you want to do.

The operator must be in list of `[ "COUNT", "COUNT_DISTINCT", "SUM", "STD_DEVIATION_UPPER_BOUND", "STD_DEVIATION_LOWER_BOUND"]`.

```
                                     "operator": ""
                                      }					  
```
For operator `[ "STD_DEVIATION_UPPER_BOUND", "STD_DEVIATION_LOWER_BOUND"]`
```
                            "operator": "",
                            "numberOfDeviationsInBound": 3
```
there is a param of numberOfDeviationsInBound, it controls how many standard deviations +/- from the mean should be displayed.
numberOfDeviationsInBound can be any non-negative double, meaning you can request non-integer values such as 1.5. A value of 0 is valid, but will simply return the average for both upper and lower bounds.
The upper and lower bounds are calculated as population metrics so they are always the same as upper_population and lower_population respectively.
###### output_local 

Required object specifying the name of result or fields which you want to save temporarily for the following steps using.   

Allowing optional string  **resultAlias**  and optional list **fields** in this object.

```      	
	                            "output_local": {
						"resultAlias":"",
						 "fields":[
							"field1",
							 ...
						     ]
					          } 				 
```
```
					}// end `reduce`
				 }// end `QUERY`
			}// end `expression`	

```
								
#### breakOnMatch

Optional boolean value that indicates whether to break out of **map** list after executing current sequence. Default is false.

```
			"breakOnMatch":
			},
```
#### nestedUpserts

Optional object to handle the case that need to generate derived data after looping multiple line level events.

```      	   		  	      
	        { 
			"nestedUpserts": {                        
```
##### nestedPath

Required string specifying a nested path with array. Format is same as above [fieldPath](../wiki/Derived-Data-Rule-Language/#fieldpath) definition

e.g. `a.b.orderLines`.

```
 	                 "nestedPath": “” 
```    
##### object

Required object specifying the fields you want to get from initial event. 

Only allow to specify field "localIdentifiers" in `sendObjectUpsertEvents.map.nestedUpserts.object` level  

```
                         "objects": {
			      "localIdentifiers": {
			       "SELECT": "localIdentifier"
                                        }
				    }
```
##### map

Required array specifying how to process event to get derived data. All fields' definitions of 
`sendObjectUpsertEvents.map.nestedUpserts.map` are same as [sendObjectUpsertEvents.map](../wiki/Derived-Data-Rule-Language#map)

```
			  "map": [
				   {
```               
###### if

Optional object specifying filter conditions. The definition of **operator** is same with [ifEvent](../wiki/Derived-Data-Rule-Language#ifevent)

```
					 "if":{
					  } 
```
```
				      }
				  ] // end `sendObjectUpsertEvents.nestedUpserts.map`
			    } // end `nestedUpserts`
			} // end `sendObjectUpsertEvents.map[1]`
		   ] // end `sendObjectUpsertEvents.map`
	}// end sendObjectUpsertEvents
} end
```

##  Other existing example rules
#####  ***`Update Order.shipmentstatus`*** 

  <details>
    <summary>RequestBody (click here to see the details)</summary>
    <pre><code> 
 {
    "ruleType": "derived",
    "name": "shipmentStatus_order_202005221410",
    "ruleId": "075b876d-b481-47b1-b316-f62fe914594e",
    "instructions": {
        "enableCollapse": true,
        "ifEvent": {
            "AND": [
                {
                    "EQUALS": [
                        {
                            "SELECT": "eventCode",
                            "type": "STRING"
                        },
                        {
                            "VALUE": "objectUpsertedEvent",
                            "type": "STRING"
                        }
                    ]
                },
                {
                    "EQUALS": [
                        {
                            "SELECT": "objectType",
                            "type": "STRING"
                        },
                        {
                            "VALUE": "Order",
                            "type": "STRING"
                        }
                    ]
                },
                {
                    "EXISTS": [
                        {
                            "SELECT": "eventDetails.changedFieldPaths.orderLines.shipmentStatus",
                            "type": "STRING"
                        }
                    ]
                }
            ]
        },
        "sendObjectUpsertEvents": {
            "objects": {
                "id": {
                    "SELECT": "eventDetails.businessObject.id"
                },
                "type": {
                    "SELECT": "eventDetails.businessObject.type"
                }
            },
            "map": [
                {
                    "sequence": 1,
                    "expression": {
                        "QUERY": {
                            "dimension": "orderLines.shipmentStatus",
                            "hint": "orderflow",
                            "reduce": {
                                "expression": {
                                    "fieldPath": "orderLines.type",
                                    "operator": "COUNT"
                                },
                                "output_local": {
                                    "resultAlias": "lineCountsByShipmentStatus"
                                }
                            }
                        }
                    }
                },
                {
                    "sequence": 2,
                    "output": {
                        "resultFieldPath": "lineCount",
                        "resultType": "int"
                    },
                    "expression": {
                        "QUERY": {
                            "hint": "orderflow",
                            "reduce": {
                                "expression": {
                                    "fieldPath": "orderLines.type",
                                    "operator": "COUNT"
                                }
                            }
                        }
                    }
                },
                {
                    "sequence": 3,
                    "output": {
                        "resultFieldPath": "shipmentStatus",
                        "resultType": "string"
                    },
                    "if": {
                        "OR": [
                            {
                                "GREATER_EQUALS": [
                                    {
                                        "ADD": [
                                            {
                                                "SELECT_LOCAL": "lineCountsByShipmentStatus.OVER_SHIPPED",
                                                "TYPE": "INT"
                                            },
                                            {
                                                "SELECT_LOCAL": "lineCountsByShipmentStatus.FULLY_SHIPPED",
                                                "TYPE": "INT"
                                            }
                                        ]
                                    },
                                    {
                                        "SELECT_LOCAL": "lineCount",
                                        "TYPE": "INT"
                                    }
                                ]
                            },
                            {
                                "GREATER_EQUALS": [
                                    {
                                        "SELECT_LOCAL": "lineCountsByShipmentStatus.OVER_SHIPPED",
                                        "TYPE": "INT"
                                    },
                                    {
                                        "SELECT_LOCAL": "lineCount",
                                        "TYPE": "INT"
                                    }
                                ]
                            }
                        ]
                    },
                    "expression": {
                        "VALUE": "OVER_SHIPPED",
                        "TYPE": "STRING"
                    }
                },
                {
                    "sequence": 4,
                    "output": {
                        "resultFieldPath": "shipmentStatus",
                        "resultType": "string"
                    },
                    "if": {
                        "GREATER_EQUALS": [
                            {
                                "SELECT_LOCAL": "lineCountsByShipmentStatus.FULLY_SHIPPED",
                                "TYPE": "INT"
                            },
                            {
                                "SELECT_LOCAL": "lineCount",
                                "TYPE": "INT"
                            }
                        ]
                    },
                    "expression": {
                        "VALUE": "FULLY_SHIPPED",
                        "TYPE": "STRING"
                    },
                    "breakOnMatch": true
                },
                {
                    "sequence": 5,
                    "output": {
                        "resultFieldPath": "shipmentStatus",
                        "resultType": "string"
                    },
                    "if": {
                        "LESS_THAN": [
                            {
                                "ADD": [
                                    {
                                        "SELECT_LOCAL": "lineCountsByShipmentStatus.OVER_SHIPPED",
                                        "TYPE": "INT"
                                    },
                                    {
                                        "SELECT_LOCAL": "lineCountsByShipmentStatus.FULLY_SHIPPED",
                                        "TYPE": "INT"
                                    }
                                ]
                            },
                            {
                                "SELECT_LOCAL": "lineCount",
                                "TYPE": "INT"
                            }
                        ]
                    },
                    "expression": {
                        "VALUE": "PARTIALLY_SHIPPED",
                        "TYPE": "STRING"
                    }
                },
                {
                    "sequence": 6,
                    "output": {
                        "resultFieldPath": "shipmentStatus",
                        "resultType": "string"
                    },
                    "if": {
                        "AND": [
                            {
                                "EQUALS": [
                                    {
                                        "SELECT_LOCAL": "lineCountsByShipmentStatus.FULLY_SHIPPED",
                                        "type": "int"
                                    },
                                    {
                                        "VALUE": 0,
                                        "type": "int"
                                    }
                                ]
                            },
                            {
                                "EQUALS": [
                                    {
                                        "SELECT_LOCAL": "lineCountsByShipmentStatus.PARTIALLY_SHIPPED",
                                        "type": "int"
                                    },
                                    {
                                        "VALUE": 0,
                                        "type": "int"
                                    }
                                ]
                            },
                            {
                                "EQUALS": [
                                    {
                                        "SELECT_LOCAL": "lineCountsByShipmentStatus.OVER_SHIPPED",
                                        "type": "int"
                                    },
                                    {
                                        "VALUE": 0,
                                        "type": "int"
                                    }
                                ]
                            }
                        ]
                    },
                    "expression": {
                        "VALUE": "NOT_SHIPPED",
                        "TYPE": "STRING"
                    },
                    "breakOnMatch": true
                }
            ]
        }
    }
}
  </code></pre>
  </details>

#####  ***`Update OrderLine.shipmentstatus`***


  <details>
    <summary>RequestBody (click here to see the details)</summary>
    <pre><code> 
 {
    "ruleType": "derived",
    "name": "shipmentStatus orderLine",
    "ruleId": "104bc01e-6752-48bd-bd18-3a05c3d365a6",
    "instructions": {
        "enableCollapse": true,
        "ifEvent": {
            "AND": [
                {
                    "EQUALS": [
                        {
                            "SELECT": "eventCode",
                            "TYPE": "STRING"
                        },
                        {
                            "VALUE": "objectUpsertedEvent",
                            "TYPE": "STRING"
                        }
                    ]
                },
                {
                    "EQUALS": [
                        {
                            "SELECT": "objectType",
                            "TYPE": "STRING"
                        },
                        {
                            "VALUE": "Order",
                            "TYPE": "STRING"
                        }
                    ]
                },
                {
                    "OR": [
                        {
                            "EXISTS": [
                                {
                                    "SELECT": "eventDetails.changedFieldPaths.orderLines.shipmentLines.quantity",
                                    "TYPE": "FLOAT"
                                }
                            ]
                        },
                        {
                            "EXISTS": [
                                {
                                    "SELECT": "eventDetails.changedFieldPaths.orderLines.quantity",
                                    "TYPE": "FLOAT"
                                }
                            ]
                        }
                    ]
                }
            ]
        },
        "sendObjectUpsertEvents": {
            "objects": {
                "id": {
                    "SELECT": "eventDetails.businessObject.id"
                },
                "type": {
                    "SELECT": "eventDetails.businessObject.type"
                }
            },
            "map": [
                {
                    "sequence": 1,
                    "nestedUpserts": {
                        "nestedPath": "eventDetails.changedData.orderLines",
                        "objects": {
                            "localIdentifiers": {
                                "SELECT": "localIdentifiers"
                            }
                        },
                        "map": [
                            {
                                "sequence": 1,
                                "output": {
                                    "resultFieldPath": "shippedQuantity",
                                    "resultType": "float"
                                },
                                "expression": {
                                    "QUERY": {
                                        "hint": "orderflow",
                                        "reduce": {
                                            "expression": {
                                                "fieldPath": "shipmentLines.quantity",
                                                "operator": "SUM"
                                            }
                                        }
                                    }
                                }
                            },
                            {
                                "sequence": 2,
                                "expression": {
                                    "QUERY": {
                                        "hint": "orderflow",
                                        "output_local": {
                                            "fields": [
                                                "quantity"
                                            ],
                                            "resultAlias": "current_orderLine"
                                        }
                                    }
                                }
                            },
                            {
                                "sequence": 3,
                                "output": {
                                    "resultFieldPath": "shipmentStatus",
                                    "resultType": "string"
                                },
                                "if": {
                                    "EQUALS": [
                                        {
                                            "SELECT_LOCAL": "shippedQuantity",
                                            "TYPE": "float"
                                        },
                                        {
                                            "SELECT_LOCAL": "current_orderLine.quantity",
                                            "TYPE": "float"
                                        }
                                    ]
                                },
                                "expression": {
                                    "VALUE": "FULLY_SHIPPED",
                                    "TYPE": "STRING"
                                },
                                "breakOnMatch": true
                            },
                            {
                                "sequence": 4,
                                "output": {
                                    "resultFieldPath": "shipmentStatus",
                                    "resultType": "string"
                                },
                                "if": {
                                    "GREATER_THAN": [
                                        {
                                            "SELECT_LOCAL": "shippedQuantity",
                                            "TYPE": "float"
                                        },
                                        {
                                            "SELECT_LOCAL": "current_orderLine.quantity",
                                            "TYPE": "float"
                                        }
                                    ]
                                },
                                "expression": {
                                    "VALUE": "OVER_SHIPPED",
                                    "TYPE": "STRING"
                                },
                                "breakOnMatch": true
                            },
                            {
                                "sequence": 5,
                                "output": {
                                    "resultFieldPath": "shipmentStatus",
                                    "resultType": "string"
                                },
                                "if": {
                                    "AND": [
                                        {
                                            "LESS_THAN": [
                                                {
                                                    "SELECT_LOCAL": "shippedQuantity",
                                                    "TYPE": "float"
                                                },
                                                {
                                                    "SELECT_LOCAL": "current_orderLine.quantity",
                                                    "TYPE": "float"
                                                }
                                            ]
                                        },
                                        {
                                            "GREATER_THAN": [
                                                {
                                                    "SELECT_LOCAL": "shippedQuantity",
                                                    "TYPE": "float"
                                                },
                                                {
                                                    "VALUE": 0,
                                                    "TYPE": "float"
                                                }
                                            ]
                                        }
                                    ]
                                },
                                "expression": {
                                    "VALUE": "PARTIALLY_SHIPPED",
                                    "TYPE": "STRING"
                                },
                                "breakOnMatch": true
                            },
                            {
                                "sequence": 6,
                                "output": {
                                    "resultFieldPath": "shipmentStatus",
                                    "resultType": "string"
                                },
                                "if": {
                                    "EQUALS": [
                                        {
                                            "SELECT_LOCAL": "shippedQuantity",
                                            "TYPE": "float"
                                        },
                                        {
                                            "VALUE": 0,
                                            "TYPE": "float"
                                        }
                                    ]
                                },
                                "expression": {
                                    "VALUE": "NOT_SHIPPED",
                                    "TYPE": "STRING"
                                },
                                "breakOnMatch": true
                            }
                        ]
                    }
                }
            ]
        }
    }
}
  </code></pre>
  </details>


## Related Topics
   - [KPI rule language](https://github.com/IBM/intelligence-suite/wiki/KPI-Rule-Language)
   - [CEP (Pattern) rule language](https://github.com/IBM/intelligence-suite/wiki/CEP-Rule-Language)


#### Parent topics:  
  - [Extending and creating custom business rules](https://github.com/IBM/intelligence-suite/wiki/Extending-and-creating-custom-business-rules:-Supply-Chain-Intelligence-Suite)

      Sample rules are provided as starting points. You can extend and customize the samples or create new data processing rules to pinpoint and address custom business needs.


  -  [Solution guide](https://github.com/IBM/intelligence-suite/wiki/)

      An implementation guide for application developers and administrators

