The Supply Chain Assistant is a resource that can help you assess supply chain problems. Use the Supply Chain Assistant to quickly find data that can help you resolve problems. 

For more information about how to use the assistant as a general user, see the [Supply Chain Assistant](https://www.ibm.com/docs/en/scis?topic=tower-supply-chain-assistant) topic in the IBM Documentation site.

Sample skills are provided as starting points. You can extend and customize the samples or create new skills to pinpoint and address custom business needs. 


## Overview
You can build skills so that the Supply Chain Business Assistant in the Control Tower can answer questions or requests that are specific to your business needs.

IBM Supply Chain Intelligence Suite includes an Supply Chain Business Assistant; a conversation AI platform. The Supply Chain Business Assistant leverages IBM Watson Assistant, which uses natural language understanding (NLU) to understand a user's request and responds accordingly. By default, the Supply Chain Business Assistant can understand a predefined set of requests.

If you are familiar with Watson Assistant, you might be aware that each assistant within a Watson Assistant plan can have only one attached skill of each type (Dialog, Action, Search). The Supply Chain Business Assistant however, provides the ability to onboard multiple **Dialog** skills. With this new capability, you can build your own **Dialog** skills and have the Supply Chain Business Assistant support your skill. To build your own skills, you simply follow the Watson Assistant skill development model with a few extensions that are specific to the Supply Chain Business Assistant. This document explains the extensions.


## Understanding the request to response flow
<img width="696" alt="image" src="https://user-images.githubusercontent.com/101208896/160247843-d33f6848-be35-43cb-8cc2-2f8ba3247ff0.png">

1. The user enters an input text utterance in the Web chat client. The Web chat client sends the input to the Supply Chain Business Assistant. A JSON Web token, representing the user and the Supply Chain Intelligence Suite data platform tenant that the user belongs to, is also sent in the request.
1. The Supply Chain Business Assistant forwards that request to each of the Watson Assistant skills that are registered for the particular Supply Chain Intelligence Suite data platform tenant. The relevant skill recognizes the Watson Assistant intent representing the goal expressed by the user in the input utterance. For more information about how to implement the necessary skill dialog logic, see Implementing the skill interface.
1. The skill sends the utterance to the Sterling Named Entity Recognition (NER) service, to check for mentions of any Sterling named entities. For more information about Sterling named entities and the Sterling NER API, see Using the Named entity recognition service.
1. The Sterling NER service analyzes the text and looks for mentions of named entities present in supply chain data for the particular Supply Chain Intelligence Suite data platform tenant.
1. The named entities recognized in the input utterance are returned to the skill, allowing it to check for any entities necessary to proceed.
1. Knowing the user's intent and the necessary entities, the skill can now respond with the ID of a Supply Chain Intelligence Suite widget and template library widget layout, and parameters for the widget layout, typically from the named entities that have been recognized.
1. The Supply Chain Business Assistant forwards the skill's response to the Web chat client.
1. The Web chat client loads the specified widget layout.
1. The Supply Chain Intelligence Suite widget and template library widget included in the layout retrieves the relevant data from the Supply Chain Intelligence Suite data platform using a GraphQL query and the provided widget parameters.
1. The widget now presents the data in the form of a card in the Web chat conversation window. A larger widget layout can be opened later on in control tower dashboards.

For details on how to extend the assistant, please view the [Adding skills to the Supply Chain Business Assistant](https://www.ibm.com/docs/en/scis?topic=skills-adding-supply-chain-business-assistant) topic in the IBM Documentation.


## Related Topics

   - [Extending the suite](https://github.com/IBM/intelligence-suite/wiki/Solution-Guide:-Supply-Chain-Intelligence-Suite#extending-supply-chain-intelligence-suite)


#### Parent topic:  
  -  [Solution guide](https://github.com/IBM/intelligence-suite/wiki/Solution-Guide:-Supply-Chain-Intelligence-Suite)