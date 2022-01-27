
The purpose of this tutorial is to give you a basic introduction to how the InfoHub data model is laid out. It is important to get a foundational understanding of the model and how the basic constructs relate to each other in order to make sense of the follow on tutorials and training. 

**Note**: The data model is being described here at a very high level. It is not intended to represent all possible data attributes.

## Basic types
InfoHub is divided into two data warehouses: a data warehouse and an event warehouse. While there are data cross references across both warehouses, they are kept physically separated because objects and events have vastly different lifecycles, operations and query patterns. Thus there are two basic types of data represented in the data model: business objects and business events. There is also a metadata model, which includes types that act on or decorate the main data model. In this tutorial, we will focus on the business rule metadata. There are many other supporting type definitions, including interfaces and enums, but they all support the existence of these three types. All processing of data inbound and outbound is predicated on operating on these three types.
![Info Hub model types](images/Tutorials/ModelIntro/IHTypes.jpeg)
* **Business Objects** - Business objects model data that is exchanged between businesses, systems, networks, applications and people. There are many types of business objects based on the context, and most of which are supply chain related. But the system is designed to model any kind of business object, supply chain related or not.
* **Business Object Events** - Business object events signify when something happens to a business object (create, update, delete, for instance). Almost every reason a business object is created or updated is due to a business object event, and so business object events form a way to track the history of what has happened to a business object and why. Unlike business objects, business object events can't be modified or deleted once created; they represent an indelible history for the effected business object.
* **Business Rules** - One of InfoHub's many strengths is its ability to pre-process data as it is being ingested, to make queries later against the outcomes of that processing much faster. A business rule is a combination of matching criteria and resulting action, which is applied to data on the way in. If the business rule's criteria matches a new business object or event upsert (update or insert), then the resulting action is played. That action could be the creation of another business object event, an upsert of another business object, or adding addition derived data to the business object affected. 

## Business Objects
The most basic building block data type in the InfoHub is the Business Object. In most cases, business objects model business data exchanged between systems as part of a business transaction, but a business object could be used to model any business data. All business objects implement two interface definitions: BusinessObject and CursoredObject.
![Objects](images/Tutorials/ModelIntro/BObjects.jpeg)
* **BusinessObject** - This interface models the metadata that all business objects must have, such as a unique identifier and timestamps for when the business object was created and last updated.
* **CursoredObject** - A cursor is a unique ID that points to a business object. Cursors are useful in listing or paginated  queries to specify "after" which object the next page of objects should contain, for example. More information on GraphQL cursors can be found [here](https://graphql.org/learn/pagination/#pagination-and-edges).

There are many business object types defined in InfoHub, depending on the business object types supported. We won't go through all of them here, but you can see a summary of all business objects supported in the [Business Object Model Overview](Business-Object-Model-Overview).

## Events
As mentioned before, events signify something happened to a business object, such as a business object was created, or updated. Strictly speaking, events could just signify that something happened, period, and not necessarily against a business object (though currently that is not the case). This opens up the possibility of supporting external events that are unrelated to business objects, such as geospatial weather or socio-economic events (typhoons or labor strikes) that could be correlated to other business objects indirectly based on location.

Currently, however, there are three types of events:
* Business Object Events
* Business Rule Events
* Error Events

### Business Object Events
Business Object Events signify an action was taken on a business object and contains details of what that event did and the time that it happened.

![Business Object Events](images/Tutorials/ModelIntro/BEvents.jpeg)

The Business Object Event model type points to a Business Object Event Details type, which details the source of the event (such as from an EDI transaction document). The Business Object Event Details also points to the [Business Object](#Business-Objects) type, which includes what in the Business Object was actually changed. 

Optionally, the Business Object Event Details could also point to a [Business Rule](#Rules) type, when if present (not null) signifies the event originated from the firing of a [Derived Data Business Rule](#Derived-Data), and what rule that was.

### Business Rule Events
Business Rule Events are created by a Business Rule acting on ingested data. If a Business Rule matches to data being ingested in InfoHub, the action of the rule is executed, normally resulting in a new Business Event being created, and the Business Rule Event signifies that this happened.

![Business Rule Events](images/Tutorials/ModelIntro/BRuleEvents.jpeg)

A Business Rule Event points to a Business Rule Event Details type, which explain why the rule fired and what were the results, in terms of the dimensions of the business object it matched with and any resulting output values generated by the rule. The Business Rule Event Details also points to the actual Business Rule that matched the data. 

Note that the details do not point to the [Business Object](#Business-Objects) acted upon. To find the resulting updated Business Object requires querying for Business Events using the ID of the rule in the Business Rule Event.

### Error Events
If an error occurs either ingesting or processing data, an Error Event is created with the details. Thus there are two types of Error Events: Ingestion and Processing. Users should query for Error Events regularly to determine if any errors exist processing their data.

![Error Events](images/Tutorials/ModelIntro/ErrorEvents.jpeg)

An Error Event points to Error Event Details, which is actually an interface that is implemented by either Ingestion Error Event Details or Processing Error Event Details, depending on the nature of the error event. 
If the error is related to the ingestion of data, such as a data model violation, then the Ingestion Error Event Details points to the [Business Event](#Business-Object-Events) signifying the event and associated data where the error occurred. 
If the error is related to processing of data, then the resulting Processing Error Event Details points to the [Business Event](#Business-Object-Events) and optionally the [Business Rule](#Rules) (if a rule was involved) that caused the error.

## Rules
Business Rules are applied to data as it is ingested into the InfoHub. Unlike Business Object and Business Events, Business Rules have no reference to other types, but instead specify the criteria that match against business objects being upserted (updated or inserted), and if there's a match, what to do as a result. The benefit of applying rules during data ingest is the efficiency of processing data per event at ingest instead of in batch asynchronously later. It also guarantees that the results of the rules are queryable at any point after data ingest without having to wait for asynchronous batch processing to occur after the fact.

The output of a Business Rule varies by rule type. Currently, there are three types of rules:
* Key Performance Indicator
* Complex Event Processing
* Derived Data

![Business Rule Events](images/Tutorials/ModelIntro/Rules.jpeg)

### Key Performance Indicator
Key Performance Indicator (KPI) rules calculate a value across all Business Events in a specified window of time. KPIs are typically values tracked to understand and monitor trends across all events and/or business objects of similar types. For example, a KPI rule could calculate the total value of Order business objects updated within an hour to gauge the trends in Order total values over time.

KPI rules have five attributes:
* Query - allows you to query for additional data in the [Business Object](#Business-Objects) not present in the business event itself, to aid in the KPI calculation.
* Window - the time window over which the calculation is to computed. A window can be expressed as a second, minute, hour, day, month or year.
* Dimension - a list of business object attributes for each of which a unique KPI is calculated for every unique value of each dimension. For instance, if the dimension is the EDI transaction type (eventDetails.eventSource.EDI.transactionType), then a separate KPI is calculated for every type of EDI transaction observed in the same window (e.g. 850, 856, etc).
* Map - a mathematical operation to transform one or more existing attributes on the event and/or associated business object to a new value. This new value is transitory and exists only to assist in the completion of the KPI metric calculation, as specified by the Reduce function.
* Reduce - a mathematical operation to calculate the new KPI metric value based on the values of all events and/or business objects being updated in the specified Window. The final value isn't calculated until the window is over.

### Complex Event Processing
Complex Event Processing (CEP) business rules look for complex patterns that typically span a sequence of business events over a period of time. A common use for complex event processing is anomaly detection - looking for an event that is an outlier within the trends among similar events.

CEP rules have three attributes:
* Dimension - a list of business object attributes for each of which a unique KPI is calculated for every unique value of each dimension.
* Pattern - a compound predicate indicating in logical form the events, attributes and values to observe in matching the complex event. Patterns may optionally specify a window of time in which the observation is to be done.
* thenOutput - at a minimum the output includes a result alias which is a label that indicates the rule fired (matched a complex event). It can also optionally include values from a business object or event for further context.

### Derived Data
Derived Data (DD) business rules will update a business object with additional data derived from observing the event and/or business object's current data. For example, a DD rule could add a field to an Order business object that provides the order data size in kilobytes if it is normally provided at ingest in bytes. In this case, the DD rule would match to Order business events that provide a business object size, then divide the size by 1000 and add a new field with the result. 

Since a primary rule of InfoHub is that all new events and business objects must be ingested through the GraphQL API, the DD rule firing results in the ingesting of a new [Business Event](#Business-Object-Events).

DD rules have three attributes:
* Event match - the pattern matching logic that identifies the target events and/or business objects for the rule.
* Upsert event - the new event resulting from matching an event and/or business object, which contains two main attributes:
  * Object - the business object being updated.
  * Map - the instructions for computing the new derived field.

# Operations
Now that we have a good overview of the types of data that exist in the InfoHub data model, we'll now shift to the operations that are possible against those types.

There are two operations that can be performed on data through the GraphQL API: queries and mutations.
## Queries
As the name suggests, a query operation returns a list of data based upon the criteria of the query.
![Business Rule Events](images/Tutorials/ModelIntro/Query.jpeg)
There are four types of queries that are possible. All queries take as input cursor details, which indicate how many items to return in the query and/or after which cursor (pointer) to start the list for pagination. They also take an advanced filter, which is a compound predicate for specifying type matching criteria. Event queries (three of them) act against the event data warehouse and also take as input details from [Business Events Details](#Business-Object-Events), which include common parameters such as timestamps around when the event(s) occurred. The fourth query is for the [Business Objects](#Business-Objects) themselves, operating against the object data warehouse.
* Error events - returns a list of [error events](#Error-Events) based on error event details, which specifies the type of error to query: ingestion or processing.
* Business Object events - returns a list of [business object events](#Business-Object-Events) based on detail input from events affecting business objects.
* Business Rule events - returns a list of [business rule events](#Business-Rule-Events) based on detail input from events stemming from the firing of a rule.
* Business objects - returns a list of [business objects](#Business-Objects) based on business object identification information as well as the name of a serialized view which is used behind the scenes to perform the query.

## Mutations
Mutations are how data is modified (created or updated). Mutations are always captured as an event. In other words, it is not possible to modify a business object outside an event, so the input to a mutation is expressed as event details. Also note that it isn't possible to delete a business object.
![Business Rule Events](images/Tutorials/ModelIntro/Mutation.jpeg)

The event details has three primary attributes:
* Business object - these are the [object details](#Business-Objects) being upserted. If it points to an existing business object, then that business object is updated using the details in this event. Otherwise, a new business object is created.
* Remove - optionally, for business objects that support lines (e.g. order lines, shipment lines, etc) this attribute lists what lines should be removed from the business object.
* Replace - optionally, for business objects that support lines (e.g. order lines, shipment lines, etc) this attribute lists a new set of lines that should replace all existing lines in the business object.
All mutations also include an event source attribute which details nature of the source from which this event originates. For example, it lists the EDI 850 order document details if this is an Order upsert event.
