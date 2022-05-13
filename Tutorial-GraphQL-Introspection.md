## Tutorial Overview

GraphQL is a query language based on a type system. GraphQL types define what objects are supported, what fields are associated with an object, and what can be queried and how, all defined by the GraphQL schema. To be able to use GraphQL APIs effectively, it is essential to have a good understanding of the Intelligence Suite data model. 

A great way to learn the Intelligence Suite data model schema is through using GraphQL introspection. Schema introspection can be a very handy tool whenever you have a question about any part of the schema, such as what objects are defined, what fields are associated with a type, what are the values of an enumeration, what kind of queries are supported, and what parameters can be used for a query, etc.

## What you will learn

At the end of this tutorial, you will learn:

* How to find all the supported types (objects, interfaces, enum, etc.)
* How to find more details of each type (such as fields for an object, or values of an enum)
* What queries are supported, and query details (such as parameters)
* What mutations are supported
* How to construct a GraphQL query based on introspection results

## Pre-reqs

* If you are new to GraphQL, please complete the [graphql.org tutorial](https://graphql.org/learn/) until you feel comfortable with GraphQL API basics.
* It is recommended to have HTTP tool such as [Postman](https://learning.postman.com/docs/postman/launching-postman/installation-and-updates/) installed, so you can save the work you do in this tutorial, and reuse them later to help with other tutorials.
* Ensure your browser is [properly configured](https://github.com/IBM/intelligence-suite/wiki/APIc-Authentication-and-Authorization) for the GraphiQL tool.

## Using documentation explorer in GraphiQL
The GraphiQL tool that you will use in this tutorial uses the very same introspection logic described in the tutorial steps below to build an interactive schema explorer right within the UI. Navigate to the GraphiQL interface by pasting this URL in your browser:
  ```
  https://api.ibm.com/infohub/run/graph/na
  ```
and note the *Docs* link in the upper-right-hand corner of the UI:

![GraphiQL Docs](https://user-images.githubusercontent.com/101208896/168279713-824cfa83-5c46-4ecf-bbd7-703cc88c0eb8.png)

When you click that link, GraphiQL performs a schema introspection request to the GraphQL API, then parses the response into a document object model (DOM) that you can then navigate. The top level Documentation Explorer is then rendered, along with a list of the top level objects in the model, which in this case are *query* and *mutation*.

![GraphiQL Docs](https://user-images.githubusercontent.com/101208896/168279782-ce32796c-5d6d-48e3-840f-8d8a9e535788.png)

From this view, you can drill down to explore all objects and their attributes. For example, here's the view after drilling into query, then the BusinessEventInput value of the eventParams attribute on Query:

![GraphiQL Docs](https://user-images.githubusercontent.com/101208896/168279869-59e01dd6-3673-4990-82da-d39008a8ef9d.png)

The tutorial will now take you through several examples of sending introspection queries to the Intelligence Suite.

## Steps

1. Complete all pre-reqs.

2. Introspect all types defined in the schema in GraphQL visual editor
  * Navigate to the GraphiQL visual editor by entering the following URL in a browser:
  ```
  https://api.ibm.com/infohub/run/graph/na
  ```
   * Paste the following GraphQL query into the left side of the editor, and click the run button on the top left side of the editor. 
   ```
  query {
    __schema {
	    types {
		  name
		  description
		  kind
		}
		queryType {
		  fields {
			name
			description
		  }
		}
      }
    }
   ```
  * Once the query is completed, you will see the query response on the right side of the editor. Look through the response, and find some examples of OBJECT, INTERFACE, and ENUM. OBJECT types are the bread and butter of GraphQL APIs. Each OBJECT has fields which expose data and maybe queried by name. INTERFACEs are list of fields which may be implemented by OBJECT types. ENUM types are sets of discrete values. We will use some of them in later exercises. 
   ![schema-response](https://user-images.githubusercontent.com/101208896/168279935-89d0a3ef-d585-49cf-856a-000bf25041fa.png)

  * Navigate to the botton of the response, and check out the list of queries supported. We will do more query introspection in a later step.
  * In GraphiQL editor, one can also use the <Docs> link on the top right corner to inspect the schema definition. 

3. Run the same GraphQL schema query in Postman.
  * Open Postman, start a new request, name it `Get Intelligence Suite schema info`.
  * Select POST from the drop down, and enter the following into the URL box: 
  ```
  https://api.ibm.com/infohub/run/graph/na
  ```
  * In the request body section, select `GraphQL`, and copy and paste the same query from previous step into the QUERY box:  
   ![postman request](https://user-images.githubusercontent.com/101208896/168280004-2ababe81-e22e-46c7-9f47-4f2ce212bbc8.png)

  * Disable SSL certificate verification in Postman (you only need to do this once): 
   ![postman security](https://user-images.githubusercontent.com/101208896/168280111-a042fb2c-c248-4431-b83e-ad28ab182bac.png)
  * Click Send, and you should see the response in the Response section below the request: 
   ![postman response](https://user-images.githubusercontent.com/101208896/168280157-90740cc1-7381-46b7-bec9-e66a2be43941.png)
    The response should be identical to the one received in previous step. Some of the benefits of doing the query in Postman are that the request can be saved, reused, cloned, and shared with others. For the remaining steps, feel free to choose either GraphiQL editor or Postman.
   
4. __Introspection of type details__. In previous two steps, we learned how to find all types defined in the schema, but the query provided us very little information about each type. For example, we still don’t know what fields are defined for any object. We will learn how to 
get detailed information about each type in this step.
  * Enter the following query into the tool of your choice: 
  ```
    query {
	  __type(name: "BusinessObjectsCursor") {
		...FullType
	  }
	}

	fragment FullType on __Type {
	  kind
	  name
	  description
	  fields(includeDeprecated: true) {
		name
		description
		args {
		  ...InputValue
		}
		type {
		  ...TypeRef
		}
		isDeprecated
		deprecationReason
	  }

	  inputFields {
		...InputValue
	  }

	  interfaces {
		...TypeRef
	  }

	  enumValues(includeDeprecated: true) {
		name
		description
		isDeprecated
		deprecationReason
	  }

	  possibleTypes {
		...TypeRef
	  }
	}

	fragment InputValue on __InputValue {
	  name
	  description
	  type {
		...TypeRef
	  }
	  defaultValue
	}

	fragment TypeRef on __Type {
	  kind
	  name
	  ofType {
		kind
		name
		ofType {
		  kind
		  name
		  ofType {
			kind
			name
			ofType {
			  kind
			  name
			  ofType {
				kind
				name
				ofType {
				  kind
				  name
				  ofType {
					kind
					name
				  }
				}
			  }
			}
		  }
		}
	  }
	}

  ```
 * Examine the response received:  `BusinessObjectsCursor` is an OBJECT type, which implements INTERFACE `Cursor`. It has three fields defined, `edges`, `pageInfo`, and `totalCount`. Field `edges` is a LIST of OBJECT `BusinessObjectEdge`, etc.  Knowing the INTERFACE can help to streamline queries with different OBJECT types in the responses.  
  ![type response](https://user-images.githubusercontent.com/101208896/168280254-8bba8f7e-648e-4965-8593-2f3415126d97.png)
 * Replace the type name in the query with some other types you picked in Step #2 or #3, and run the query again, and check the responses to understand the type definitions.
 
5. __Types associated with an interface__. Although the query shown in Step #4 can be used for any type, one may prefer simpler responses for specific types, such as INTERFACE or ENUM. In this step we will show how to get a clean list of OBJECTS which implement a given INTERFACE. From GraphQL API client perspective, knowing the INTERFACE an OBJECT implements can help to streamline query responses. 
  * In previous step, we saw an OBJECT which implements INTERFACE “Cursor”. Use the following query to find out all OBJECTS which implements the same INTERFACE.
  ```
query {
  __type(name: "Cursor") {
    name
    kind
    description
    possibleTypes {
      name
      kind
      description
    }
  }
}  
  ```
  * The response shows all the Cursor OBJECTS defined in the Intelligence Suite.
  ![interface query response](https://user-images.githubusercontent.com/101208896/168280307-6a188c11-129b-446b-88c3-5f8da343fc82.png)
  * Pick another interface you identified in Step #2 or Step #3, put it into the query and run it to find all associated OBJECTs.
  
6. __ENUM values__.  The Intelligence Suite uses numerous ENUMs in the schema. An ENUM type simply defines a set of discrete values, such as Intelligence Suite ENUM type `BusinessObjectType` provides a list of all business objects defined in the schema. This step shows a simply query to get the value list of an ENUM.

  * Copy and paste the following query into the tool of your choice, and run the query.
  ```
query {
  __type(name: "BusinessObjectType") {
    name
    kind
    description
    enumValues {
      name
      description
    }
  }
}
  ```
  * Check the result to see all object types listed under ENUM `BusinessObjectType`.  This list will give you an idea what business data objects are supported in the API.
  ![ENUM query response](https://user-images.githubusercontent.com/101208896/168280365-04062657-7a53-450e-9057-9a8964ba8884.png)
  * Replace the type with another ENUM type picked in Step #2 or Step #3, and re-run the query to see the value list for that ENUM.
  
7. __Query definitions__. All GraphQL queries supported are defined in a special type `Query` in the schema. You can use the query defined in Step #4 to get the related information. Here we will provide a cleaner version specific for type `Query`.
  * Run the following GraphQL query in your tool:
  ```
	query {
	  __type(name: "Query") {
		...QueryType
	  }
	}

	fragment QueryType on __Type {
	  fields {
		name
		description
		type {
			name
			kind
		}
		args {
		  name
		  description
		  type {
			  name
			  kind
		  }
		}
	  }
	}
  ```
  * Examine the response. Each supported query is shown as a field in the response. There are currently a total of 4 queries defined in the schema. One of the queries is `businessObjectEvents` which returns a `BusinessEventCursor`.  This query can take 5 different parameters, one of which is `advancedFilter` of OBJECT type `BooleanExp`, etc.
  ![query def response](https://user-images.githubusercontent.com/101208896/168280437-a0b5942c-37c0-4243-8f32-c775bdf595f1.png)
 
8. __Mutation definitions__. Mutation is another schema type which defines all mutations supported by the API. Unlike GraphQL query APIs which are used for data fetching, GraphQL mutation APIs are provided to modify data on the server. Replace `Query` with `Mutation` in the above query (Step #7), and check out all InforHub mutation definitions, i.e. what kind of data manipulations are supported through the Intelligence Suite GraphQL API.

9. __Putting all together__. By now we have learned how to find all types supported, and how to find the details of each type. Sample queries were provided for INTERFACE, ENUM, Query, Mutation. These should provide you sufficient resources to get started on constructing your very first Intelligence Suite GraphQL query. 
  * Use query in Step #7 to find the definition of a query for `businessRuleEvents`.
  * Use query in Step #4 to find out the details of the response type.
  * Use query in Step #4 to find out the details of each query parameter.
  * Based on the results of the above steps, construct a GraphQL query for `businessRuleEvents`. Don’t worry if your query does not run, as you may need additional information to get it work. But this exercise will get you prepared for [Tutorial Query 101](Tutorial-Query-101).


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
  -  [Querying data in your organization](https://github.com/IBM/intelligence-suite/wiki/Querying-data-in-your-organization)
