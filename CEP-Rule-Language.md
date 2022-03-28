##  An example rule
<details>	
<summary>view example...</summary>
<pre><code> 
"name":"This followed by that",                      // required; unique in tenant
"tenantId": "6ae993ba-b735-44db-80a5-217d00ab9e3d",  // optional; default=global
"createdAt": "2020-01-08T21:09:10Z",                 // generated; readonly
"updatedAt": "2020-01-08T21:09:10Z",                 // generated; readonly
"ruleId": "2a3ad919-fd09-4667-8dfc-da1e552f8e44",    // generated; readonly
"version": 1.0,                                      // generated; readonly
"status": {                                          // generated; readonly
        "code": "live",
        "details": "Version 1.0 of this rule is live and processing."
},
"instructions: {                                     // required
 "dimension": [	                                     // optional
            {
                "fieldPath": "eventDetails.businesssObject.supplierId
                "type": "String"
            }
 ]
 "pattern" : {
   "ifEvent": {                                      // required
	       "condition": {                        // required
	       		//Boolean expression	              
	       }
	       "repeated": {                         // optional
  	           "minOccurences": 3		     // optional
	           "maxOccurences": 5		     // optional
		   "consecutive": true               // optional; default=false
	           "withoutEvent": {                 // optional
		       // boolean expression
	           }
 	           "allowCombinations": true .       // optional; default=false
	       }

   }

   "andThenEvents: [                                 // optional
           {
	       "optional": true	                     // optional; default=false
	       "condition": { 	                     // required
		    // boolean expresssion			      
	       }
	       "shouldOccur": false                  // optional; default=true
	       "consecutive": true                   // optional; default=false
               "withoutEvent": {                     // optional
		    // boolean expression				      
	       }
 	       "allowCombinations": true             // optional; default=false   
	   }
   ]
   "within": {		                             // optional
	       "timeWindow": 60			     // required
	       "fieldPath":"timestampEventOccurred"  // optional
   }
 }

 "thenOutput": {				     // required      
                "resultAlias":"<name of the pattern>"
		//allow mapping?
		"resultContext": [                   // optional
		   {
                	   "fieldPath": "eventDetails.businessObject.id
                   }
		   {
                	   "fieldPath": "eventDetails.businessObject.orderValue
                   }
                ]
  }
}
</code></pre>
</details>


# Rule instructions documentation

```
"instructions: {
```
## dimension
Optional partitioning of the events by a certain field; eg order id, etc
```
 "dimension": [						      
            {
                "fieldPath": "eventDetails.businesssObject.suppliedId
                "type": "String"
            }
 ]
```
## pattern
Sequence of events to detect
```
 "pattern" : {
```
### ifEvent
Required initial event
```
   "ifEvent": {
```
#### condition
Required condition for the initial event
```
	       "condition": {
	       		// boolean expression 
	       }
```
#### repeated
Optional conditions on how many times the event must repeat itself
Not allowed if 'andThenEvents" is specified
```
	       "repeated": {		
```
##### minOccurrences
Optional integer specifying minimum number of times the event should occur

Dev note: if no max, use timesNOrMore(n), if n=0,use oneOrMore(), if min==0 use optional()   
```   	      
  	           "minOccurences": 3	
```	     	
##### maxOccurrences
Optional integer specifying the maximum number of times the event should occur

Dev note: if min==max just use times(n,m) .....greedy????
```
	           "maxOccurences": 3
```
##### consecutive
Optional boolean specifying whether the event must immediately follow the preceding event or whether
another (different) event can occur in between. Defaults to false.

Dev note: if min is specified but max is not, then either a 'within window' or 'unlessEvent condition' are required (for state clearing)
```      
		   "consecutive": true  
```
##### withoutEvent
Optional boolean expression that invalidates any prior matched pattern state

Only valid when min/maxOccurences are specified

Dev note: perhaps rename this 'unlessEvent'
```      	   		  	      
	           "withoutEvent": {  
                       //boolean expression
	           }
```
##### allowCombinations
Optional boolean. Defaults to false

Not valid if consecutive is true
```
 	           "allowCombinations": true
```    
``` 
	       } // end `repeated`
   } // end `ifEvent`
```
### andThenEvents
Optional **list** of events that need to follow the initial event

Not allowed if 'repeated' is provided on 'ifEvent'
```
   "andThenEvents: [					      
           {
```
#### optional
Optional boolean value indicating whether this event is required in the sequence of events. Defaults to false
```
	       "optional": true
```
#### condition
Required boolean expression describing the event that should occur

Dev note: can consider allowing compute on prior events "context" via iterativeCondition; need special syntax for that; note, this can be costly 
```
	       "condition":  {
			//boolean expression
	       }
```
#### shouldOccur
Optional boolean value indicating whether the event should or should not occur. Defaults to true; pass false to require that the event does NOT occur.
```
	       "shouldOccur": false
```
#### consecutive
Optional boolean specifying whether the event must immediately follow the preceding event or whether
another (different) event can occur in between. Defaults to false.
```
	       "consecutive": true/false
```
#### withoutEvent
Optional boolean expression that invalidates any prior matched pattern state; ie stops this pattern from firing

Dev note: perhaps rename this 'unlessEvent'
```
               "withoutEvent": { 
			//boolean expression
	       }
```
#### allowCombinations
Optional boolean. Defaults to false

Not valid if consecutive is true
```
 	       "allowCombinations": true	
```
```      
	   } // end sample event in andThenEvents
   ] // end `andThenEvents` array
```

### within
Optional time window within which the entire pattern (start to end) must occur
```
   "within": {	
```
#### timeWindow 
Required time in seconds

OM note: need millis?
``` 
	       "timeWindow": long
```
#### fieldPath
Optional path to field in the event that contains the time to use.
Defaults to  timestampEventRecieved
```
	       "fieldPath":"timestampEventOccurred"
```
```
   } // end `within`
```
```
 } // end `pattern`
```
## thenOutput
Required output definition. Includes the name of the pattern that fired.
Optional contextual fields to include in output.
```
 "thenOutput": {					      
                "resultAlias":"<name of the pattern>"
		//allow mapping?
		"resultContext": [
		   {
                	   "fieldPath": "eventDetails.businessObject.id
                   }
		   {
                	   "fieldPath": "eventDetails.businessObject.orderValue
                   }
                ]
  } // end `thenOutput`
```
```
} // end `instructions`
```


## Related Topics
   - [KPI rule language](https://github.com/IBM/intelligence-suite/wiki/KPI-Rule-Language)
   - [Derived data rule language](https://github.com/IBM/intelligence-suite/wiki/Derived-Data-Rule-Language)


#### Parent topics:  
  - [Extending and creating custom business rules](https://github.com/IBM/intelligence-suite/wiki/Extending-and-creating-custom-business-rules:-Supply-Chain-Intelligence-Suite)

      Sample rules are provided as starting points. You can extend and customize the samples or create new data processing rules to pinpoint and address custom business needs.


  -  [Solution guide](https://github.com/IBM/intelligence-suite/wiki/)

      An implementation guide for application developers and administrators


