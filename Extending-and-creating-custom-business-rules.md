A business rule allows implementors to extend the business logic to solve complex custom problems.  While some problems can be detected and analyzed with simple data queries, other (more complex) problems require advanced analysis and computation such as **geospatial correlations** , **reoccurring patterns** of events over rolling time windows and **complex aggregations** across related data.


<img width="1182" alt="image" src="https://user-images.githubusercontent.com/101208896/160249656-7b6dc65b-8314-42b3-9989-f8601342bf7d.png">


Sample rules are provided as starting points. You can extend and customize the samples or create new data processing rules to pinpoint and address custom business needs. 


## Overview
There are three main types of data processing rules:
* **Key Performance Indicator Rules** 

   Pre-compute critical metrics for your mission critical dashboards.

* **Complex Event Processing (aka Pattern) Rules**

   Discover sequences of events over rolling time windows, in real-time.

* **Derived Data Rules**

   Transform multiple data sources into new forms of data.

<img width="566" alt="image" src="https://user-images.githubusercontent.com/101208896/160434005-089d6e9a-36d8-4063-8f17-60650255ea74.png">

## How the rules process data
Business rules are applied to data as it is ingested into the suite. Implementors can specify the rule criteria to match against and what to do when that occurs. The benefit of applying rules during data ingest is the efficiency of processing data per event at ingest instead of in batch asynchronously later. It also guarantees that the results of the rules are queryable at any point after data ingest without having to wait for asynchronous batch processing to occur after the fact.

<img width="1983" alt="image" src="https://user-images.githubusercontent.com/101208896/160250411-59d9748e-6461-4065-a4be-9261d30dbbe0.png">

## How the rules get deployed
Business rules are deployed through the suite's advanced business logic deployment engine, which allows you to deploy custom business logic to the cloud in seconds.  All rules deployed by the deployment engine are:
* Deployed in seconds
* Auto-scaling
* Highly efficient
* Secured by IBM security best practices

<img width="1981" alt="image" src="https://user-images.githubusercontent.com/101208896/160250367-7b628f78-e9b5-4335-b872-1170db7cb523.png">


## Key Performance Indicator (KPI) rules
Key Performance Indicator (KPI) rules calculate a value across all Business Events in a specified window of time. KPIs are typically values tracked to understand and monitor trends across all events and/or business objects of similar types. For example, a KPI rule could calculate the total value of Order business objects updated within an hour to gauge the trends in Order total values over time.

KPI rules have five attributes:

* Query - allows you to query for additional data in the Business Object not present in the business event itself, to aid in the KPI calculation.
* Window - the time window over which the calculation is to computed. A window can be expressed as a second, minute, hour, day, month or year.
* Dimension - a list of business object attributes for each of which a unique KPI is calculated for every unique value of each dimension. For instance, if the dimension is the EDI transaction type (eventDetails.eventSource.EDI.transactionType), then a separate KPI is calculated for every type of EDI transaction observed in the same window (e.g. 850, 856, etc).
* Map - a mathematical operation to transform one or more existing attributes on the event and/or associated business object to a new value. This new value is transitory and exists only to assist in the completion of the KPI metric calculation, as specified by the Reduce function.
* Reduce - a mathematical operation to calculate the new KPI metric value based on the values of all events and/or business objects being updated in the specified Window. The final value isn't calculated until the window is over.

<details>
   <summary>view an example KPI rule...</summary>
<pre><code>
{
    "name":"Daily document volume by transaction type",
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
                "resultAlias":"dailyDocumentVolume",
                "resultType":"long"
            }
        }
    }
}
</pre></code>
</details>

For more information on everything you can do with a KPI rule, see the [KPI rule language](https://github.com/IBM/intelligence-suite/wiki/KPI-Rule-Language)

#### See also:
  - [KPI rule language](https://github.com/IBM/intelligence-suite/wiki/KPI-Rule-Language)

    Reference documentation for all the features of a KPI rule.

  - [KPI 101 Tutorial](https://github.com/IBM/intelligence-suite-data-platform/wiki/Tutorial-KPI-101)

    Register a KPI metric rule and query for the results.

  - [KPI 102 Tutorial](https://github.com/IBM/intelligence-suite-data-platform/wiki/Tutorial-KPI-102)

    Register a KPI metric rule that uses additional rule features like maps and filters.

## Complex Event Processing (CEP) pattern detection rules
Complex Event Processing (CEP) business rules look for complex patterns that typically span a sequence of business events over a period of time. A common use for complex event processing is anomaly detection - looking for an event that is an outlier within the trends among similar events.

CEP rules have three attributes:

* Dimension - a list of business object attributes for each of which a unique KPI is calculated for every unique value of each dimension.
* Pattern - a compound predicate indicating in logical form the events, attributes and values to observe in matching the complex event. Patterns may optionally specify a window of time in which the observation is to be done.
* thenOutput - at a minimum the output includes a result alias which is a label that indicates the rule fired (matched a complex event). It can also optionally include values from a business object or event for further context.

 <details>
   <summary>view an example pattern rule...</summary>

<pre><code>
{
    "name": "Repeated spikes in demand",
    "ruleType": "CEP",
    "status": {
      "code": "live",
      "details": "Version 1.0 of this rule is live and processing"
    }
    "instructions": {
      "pattern": {
        "within": {
          "timeWindow": 120,
          "fieldPath": "eventDetails.businessObject.customAttributes.timeOfLastDemandPlanSpikeString"
        },
        "ifEvent": {
          "condition": {
            "and": [
              {
                "equals": [
                  {
                    "select": [
                      "eventDetails.rule.logicalName",
                      "string"
                    ]
                  },
                  {
                    "value": [
                      "SingleSpikeInDemand",
                      "string"
                    ]
                  }
                ]
              },
              {
                "equals": [
                  {
                    "select": [
                      "eventCode",
                      "string"
                    ]
                  },
                  {
                    "value": [
                      "objectUpsertEvent",
                      "string"
                    ]
                  }
                ]
              }
            ]
          },
          "repeated": {
            "maxOccurrences": 3,
            "minOccurrences": 3
          }
        }
      },
      "dimension": [
        {
          "fieldPath": "eventDetails.businessObject.id",
          "type": "String"
        }
      ]
    },
    "thenOutput": {
      "resultAlias": "repeatedProductDemandSpikes",
      "resultContext": [
        {
          "fieldPath": "eventDetails.businessObject.id",
          "type": "string"
        },
        {
          "fieldPath": "eventDetails.businessObject.type",
          "type": "string"
        },
        {
          "fieldPath": "eventDetails.businessObject.customAttributes.timeOfLastDemandPlanSpikeString",
          "type": "string"
        }
      ]
    },
    "createdAt": "2021-04-23T09:03:27Z",
    "version": 1,
    "isGloballyVisible": false,
    "updatedAt": "2021-04-23T09:03:27Z"
  }
</pre></code>
</details>

For more information on everything you can do with a CEP pattern rule, see the [CEP (pattern) rule language](https://github.com/IBM/intelligence-suite/wiki/CEP-Rule-Language)

#### See also:
  - [CEP (pattern) rule language](https://github.com/IBM/intelligence-suite/wiki/CEP-Rule-Language)

    Reference documentation for all the features of a Complex Event Processing (pattern) rule.

  - [Complex Event Processing 101 Tutorial](https://github.com/IBM/intelligence-suite-data-platform/wiki/Tutorial-CEP-101)
     
     Create a new Complex Event Processing (pattern) rule and query the sample results.

## Derived Data Processing rules
Derived Data (DD) business rules will update a business object with additional data derived from observing the event and/or business object's current data. For example, a DD rule could add a field to an Order business object that provides the order data size in kilobytes if it is normally provided at ingest in bytes. In this case, the DD rule would match to Order business events that provide a business object size, then divide the size by 1000 and add a new field with the result.

When a Derived Data rule is triggered, it results in the ingesting of a new Business Event.

Derived Data rules have three attributes:

* Event match - the pattern matching logic that identifies the target events and/or business objects for the rule.
* Upsert event - the new event resulting from matching an event and/or business object, which contains two main attributes:
   * Object - the business object being updated.
   * Map - the instructions for computing the new derived field.

Derived Data rules support many complex operators such as **geo spatial correlation**, mathematical operators and **complex aggregations** such as `count`, `sum` and `standard deviation`.

<details>
    <summary>view the basic example derived data rule from tutorial 101 ...</summary>
    <pre><code> 
 {
      "instructions": {
          "ifEvent": {
              "AND": [
                  {
                      "EQUALS": [
                          {
                              "SELECT": "eventCode",
                              "TYPE": "STRING"
                          },
                          {
                              "VALUE": "objectUpsertEvent",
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
                              "VALUE": "Shipment",
                              "TYPE": "STRING"
                          }
                      ]
                  },
                  {
                      "EXISTS": [
                          {
                              "SELECT": "eventDetails.businessObject.actualTimeOfArrival",
                              "type": "STRING"
                          }
                      ]
                  },
                  {
                    "EXISTS":[
                        {
                            "SELECT":"eventDetails.businessObject.requestedTimeOfArrival",
                            "type":"STRING"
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
                      "output": {
                          "resultFieldPath": "status",
                          "resultType": "STRING"
                      },
                      "if": {
                          "GREATER_THAN": [
                              {
                                  "SELECT": "eventDetails.businessObject.actualTimeOfArrival",
                                  "type": "STRING"
                              },
                              {
                                  "SELECT": "eventDetails.businessObject.requestedTimeOfArrival",
                                  "type": "STRING"
                              }
                          ]
                      },
                      "expression": {
                          "VALUE": "SHIPPED_LATE"
                      },
                      "breakOnMatch": true
                  }
              ]
          }
      }
  }
    </code></pre>
</details>

 <details>
    <summary>view an example derived data rule that uses an aggregate query of sub objects to compute an overall status...</summary>
    <pre><code> 
  {
      "instructions": {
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
                              },
                              "output_local": {
                                  "fields": [
                                      "totalLineCount"
                                  ],
                                  "resultAlias": "current_order"
                              }
                          }
                      }
                  },
                  {
                      "sequence": 2,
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
                                          "SELECT_LOCAL": "current_order.totalLineCount",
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
                                          "SELECT_LOCAL": "current_order.totalLineCount",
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
                      "sequence": 3,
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
                                  "SELECT_LOCAL": "current_order.totalLineCount",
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
                      "sequence": 4,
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
                                  "SELECT_LOCAL": "current_order.totalLineCount",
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
                      "sequence": 5,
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
      },
      "name": "shipmentStatus_order_20200413",
      "ruleType": "derived"
  }
  </code></pre>
  </details>




<details>
  <summary>view an example geo spatial correlation derived data rule...</summary>

<pre><code>
{
    "name": "location weather advisories",
    "instructions": {
        "ifEvent": {
            "OR": [
                {
                    "AND": [
                        {
                            "EQUALS": [
                                {
                                    "SELECT": "eventCode",
                                    "TYPE": "STRING"
                                },
                                {
                                    "VALUE": "objectAdhocUpsertedEvent",
                                    "TYPE": "STRING"
                                }
                            ]
                        },
                        {
                            "EQUALS": [
                                {
                                    "SELECT": "eventDetails.businessObject.type",
                                    "TYPE": "STRING"
                                },
                                {
                                    "VALUE": "Location",
                                    "TYPE": "STRING"
                                }
                            ]
                        },
                        {
                            "AND": [
                                {
                                    "OR": [
                                        {
                                            "EXISTS": [
                                                {
                                                    "SELECT": "eventDetails.changedFieldPaths.coordinates",
                                                    "TYPE": "STRING"
                                                }
                                            ]
                                        },
                                        {
                                            "EXISTS": [
                                                {
                                                    "SELECT": "eventDetails.changedFieldPaths.includeInCorrelation",
                                                    "TYPE": "STRING"
                                                }
                                            ]
                                        }
                                    ]
                                }
                            ]
                        }
                    ]
                },
                {
                    "AND": [
                        {
                            "EQUALS": [
                                {
                                    "SELECT": "eventCode",
                                    "TYPE": "STRING"
                                },
                                {
                                    "VALUE": "objectAdhocUpsertedEvent",
                                    "TYPE": "STRING"
                                }
                            ]
                        },
                        {
                            "EQUALS": [
                                {
                                    "SELECT": "eventDetails.businessObject.type",
                                    "TYPE": "STRING"
                                },
                                {
                                    "VALUE": "ExternalEvent",
                                    "TYPE": "STRING"
                                }
                            ]
                        },
                        {
                            "AND": [
                                {
                                    "OR": [
                                        {
                                            "EXISTS": [
                                                {
                                                    "SELECT": "eventDetails.changedFieldPaths.locationCoordinates",
                                                    "TYPE": "STRING"
                                                }
                                            ]
                                        },
                                        {
                                            "EXISTS": [
                                                {
                                                    "SELECT": "eventDetails.changedFieldPaths.radius",
                                                    "TYPE": "STRING"
                                                }
                                            ]
                                        },
                                        {
                                            "EXISTS": [
                                                {
                                                    "SELECT": "eventDetails.changedFieldPaths.radiusUnit",
                                                    "TYPE": "STRING"
                                                }
                                            ]
                                        },
                                        {
                                            "EXISTS": [
                                                {
                                                    "SELECT": "eventDetails.changedFieldPaths.forecastedEnd",
                                                    "TYPE": "STRING"
                                                }
                                            ]
                                        },
                                        {
                                            "EXISTS": [
                                                {
                                                    "SELECT": "eventDetails.changedFieldPaths.start",
                                                    "TYPE": "STRING"
                                                }
                                            ]
                                        },
                                        {
                                            "EXISTS": [
                                                {
                                                    "SELECT": "eventDetails.changedFieldPaths.actualEnd",
                                                    "TYPE": "STRING"
                                                }
                                            ]
                                        }
                                    ]
                                }
                            ]
                        }
                    ]
                }
            ]
        },
        "sendObjectUpsertEvents": {
            "objects": {
                "type": {
                    "value": "CorrelationIssue"
                }
            },
            "map": [
                {
                    "sequence": "1.0",
                    "if": {
                        "POINTS_IN_CIRCLES": {
                            "circle": {
                                "objectType": "ExternalEvent",
                                "origin": "SELECT(locationCoordinates)",
                                "radius": "SELECT(radius)",
                                "radiusUnit": "SELECT(radiusUnit)"
                            },
                            "point": {
                                "objectType": "Location",
                                "businessObjectCoordinatesFieldPath": "coordinates",
                                "criteria": {
                                    "AND": [
                                        {
                                            "EQUALS": {
                                                "SELECT": "type",
                                                "VALUE": "Location"
                                            }
                                        },
                                        {
                                            "EQUALS": {
                                                "SELECT": "includeInCorrelation",
                                                "VALUE": "true"
                                            }
                                        }
                                    ]
                                }
                            },
                            "pointsInCirclesBatchInterval": "3.minutes"
                        }
                    },
                    "outputManyIfNotNull": {
                        "globalIdentifiers[name=id].value": "CONCATENATE(SELECT_LOCAL(point.id),SELECT_LOCAL(circle.id))",
                        "externalEventRadius": "SELECT_LOCAL(circle.radius)",
                        "externalEventRadiusUnit": "SELECT_LOCAL(circle.radiusUnit)",
                        "externalEventLocationCoordinates": "SELECT_LOCAL(circle.locationCoordinates)",
                        "startDate": "SELECT_LOCAL(circle.start)",
                        "expirationDate": "SELECT_LOCAL(circle.forecastedEnd)",
                        "businessObjectCoordinatesFieldPath": "VALUE(coordinates)",
                        "businessObjectCoordinates": "SELECT_LOCAL(point.coordinates)"
                    }
                }
            ]
        }
    }
}
</pre></code>
</details>

For more information on everything you can do with a derived data rule, see the [derived data rule language](https://github.com/IBM/intelligence-suite/wiki/Derived-Data-Rule-Language)

#### See also:
  - [Derived data rule language](https://github.com/IBM/intelligence-suite/wiki/Derived-Data-Rule-Language)

    Reference documentation for all the features of a derived data rule.

  - [Derived Data 101 Tutorial](https://github.com/IBM/intelligence-suite-data-platform/wiki/Tutorial-Derived-Data-101)
    
     Register a simple Derived Data rule that looks for simple field values, calculates a new field value and then stores the new value on the object by issuing an Object Upsert event.


## Related Topics

   - [Extending the suite](https://github.com/IBM/intelligence-suite/wiki#extending-the-intelligence-suite)
 
      Identify new problems that you need to solve, automate actions and recommendations and gain insight into your data through advanced analytics and rule processing

   - [Exploring the data model](https://github.com/IBM/intelligence-suite/wiki/Exploring-the-data-model)

      The data model demonstrates the relationships between the data objects used by the Intelligence Suite. The data that you load are used to populate the Control Tower dashboards and details pages.

   - [KPI rule language](https://github.com/IBM/intelligence-suite/wiki/KPI-Rule-Language)

   - [CEP (Pattern) rule language](https://github.com/IBM/intelligence-suite/wiki/CEP-Rule-Language)

   - [Derived data rule language](https://github.com/IBM/intelligence-suite/wiki/Derived-Data-Rule-Language)



#### Parent topic:  
  -  [Solution guide](https://github.com/IBM/intelligence-suite/wiki/)