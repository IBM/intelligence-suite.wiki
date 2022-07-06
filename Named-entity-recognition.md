# Overview

Sterling provides a Named entity recognition (NER) service, which analyzes natural language text and finds domain-specific entities. The service is tightly integrated with the Intelligence Suite data platform. In fact, this service listens to events on our data platform in order to automatically populate the named entities that your tenant supports. 

For details on how to use the NER api, please see our [NER api documentation](https://developer.ibm.com/apis/catalog/scintellsuite--supply-chain-intelligence-suite/api/API--scintellsuite--named-entities-recognition-service/#post998085110).

## Supported entities

The service is preconfigured to recognize the following entities: Mapping of entity type to the Supply Chain Intelligence Suite data platform data model:

| Entity type | Supply Chain Intelligence Suite data platform object | Supply Chain Intelligence Suite data platform attribute |
| --------- | -------- | -------- |
| category_name | Catalog | code |
| location_locationIdentifier | Location | locationIdentifier |
| location_name | Location | locationName |
| location_group | Location | locationGroupName |
| product_name | Product | name |
| part_number | Product |  partNumber |
| product_plannerCode | Product | plannerCode |
| organization_name | Organization | name |
| organization_identifier | Organization | organizationIdentifier |
| order_orderIdentifier | Order | orderIdentifier |


## Configuring Watson Assistant to use NER

You can use the /recognize API directly from your Watson Assistant skill. You need to configure a webhook within your skill to call this API. For more information about Watson Assistant webhooks, see [Making a programmatic call from dialog](https://cloud.ibm.com/docs/assistant?topic=assistant-dialog-webhooks). See our daily report sample skill for an [example webhook configuration](https://github.com/IBM/supply-chain-assistant-daily-reports/blob/2328cf0813998db827e3b582ebe399c4c38abea5/src/skill.json#L83).