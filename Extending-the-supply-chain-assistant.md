## Overview

IBM Intelligence Suite includes a Supply Chain Business Assistant; a conversation AI platform. The Supply Chain Business Assistant leverages IBM Watson Assistant (WA), which uses natural language understanding (NLU) to understand a user's request and respond accordingly. By default, the Supply Chain Business Assistant can understand a predefined set of requests on inventory, shipments, orders, and more. However, our platform is extensible, allowing you to build custom skills on top in order to extend the Supply Chain Business Assistant to meet your specific business needs. 

To build your own skills, you simply follow the Watson Assistant skill development model with a few extensions that are specific to the Supply Chain Business Assistant. In this page, we explain how to build a WA dialog skill that integrates with the Supply Chain Business Assistant as well as how to register it within our system. You may also refer to any of our [sample skills](https://github.com/IBM/supply-chain-assistant-daily-reports) as a starting point for your implementation.


## How it works

<img width="696" alt="image" src="https://user-images.githubusercontent.com/101208896/160247843-d33f6848-be35-43cb-8cc2-2f8ba3247ff0.png">

1. The user enters an input text utterance in the Web chat client. The Web chat client sends the input to the Supply Chain Business Assistant. A JSON Web token, representing the user and the Intelligence Suite data platform tenant that the user belongs to, is also sent in the request.
1. The Supply Chain Business Assistant forwards that request to each of the Watson Assistant skills that are registered for the particular Intelligence Suite data platform tenant. The relevant skill recognizes the Watson Assistant intent representing the goal expressed by the user in the input utterance. For more information about how to implement the necessary skill dialog logic, see Implementing the skill interface.
1. The skill sends the utterance to the Sterling Named Entity Recognition (NER) service, to check for mentions of any Sterling named entities. For more information about Sterling named entities and the Sterling NER API, see Using the Named entity recognition service.
1. The Sterling NER service analyzes the text and looks for mentions of named entities present in supply chain data for the particular Intelligence Suite data platform tenant.
1. The named entities recognized in the input utterance are returned to the skill, allowing it to check for any entities necessary to proceed.
1. Knowing the user's intent and the necessary entities, the skill can now respond with the ID of an Intelligence Suite widget and template library widget layout, and parameters for the widget layout, typically from the named entities that have been recognized.
1. The Supply Chain Business Assistant forwards the skill's response to the Web chat client.
1. The Web chat client loads the specified widget layout.
1. The Intelligence Suite widget and template library widget included in the layout retrieves the relevant data from the Intelligence Suite data platform using a GraphQL query and the provided widget parameters.
1. The widget now presents the data in the form of a card in the Web chat conversation window. A larger widget layout can be opened later on in the main dashboards.

Below we detail how you might extend this experience by building and registering your own custom skills.

## How to build custom skills

Learn how to quickly build a Watson Assistant skill that you can integrate with the Supply Chain Business Assistant.

Before beginning, you will need to:

- Have an IBM account that is subscribed to IBM Watson Assistant. To register for an account, see [Watson Assistant](https://www.ibm.com/cloud/watson-assistant).
- Ensure that you are familiar with the Watson Assistant programming model. To read about the programming model, see the [Watson Assistant documentation](https://cloud.ibm.com/docs/assistant?topic=assistant-skill-dialog-add).

The following example provides a quick walk-through on how to a build skill for our platform. This example is adopted from our [daily status sample skill](https://github.com/IBM/supply-chain-assistant-daily-reports). In that sample, we provide natural language access to your inventory for a given product category, by allowing users to ask questions on the order of "get the morning report for Pharma?", where "Pharma" is a product category representing pharmaceuticals. Note that the question "get the morning report for X" is not supported out-of-the-box by our Supply Chain Business Assistant. You are trying to _extend_ the assistant to accomodate for this new custom use case.

To build the skill, you will need to follow these steps:

_Intents_

Your skill needs to recognize natrual language requests for the morning report. Create an intent to recognize natural language requests for daily status. Name this intent `#quickstart_morning_status` and add the following training samples to capture the expected end-user natural language usage:
   ```
   get the morning report
   how are things this morning
   What is my start of day report?
   ```

_Business Entities_

Your skill needs to recognize Infohub business data entities, such as product categories. Enable your skill to recognize these entities by configuring a webhook that utilizes our [named entity recognition (NER) API](https://developer.ibm.com/apis/catalog/scintellsuite--supply-chain-intelligence-suite/api/API--scintellsuite--named-entities-recognition-service/#post998085110). NER gives us a means of indentifying Infohub business entities present in natural language. For example, it tells us that "Pharma" is a `product_category` entity in the text "show me my morning report for Pharma". Our sample skill illustrates the webhook configuration [here](https://github.com/IBM/supply-chain-assistant-daily-reports/blob/2328cf0813998db827e3b582ebe399c4c38abea5/src/skill.json#L83). For information about integrating with NER, see [configuring the webhook](https://ibmdocs-test.mybluemix.net/docs/en/SCIS_test/topics/r_ai_ner.html#ner__configurewebhook). With the webhook enabled, you will be able to access the product category at runtime through a context variable like `$sterling_entities.category_name`.

_Dialog_

Now that your skill can recognize the required intents and entities, develop the dialog tree that allows your skill to return the appropriate data visualizations to your end users. These data visualizations are implemented as UIHub layout templates, which are responsible for gathering and displaying the inventory data of interest; in this case, inventory for a product category.

   Now, there are multiple ways to encode a dialog tree with Watson Assistant, but we illustrate [one approved paradigm](https://github.com/IBM/supply-chain-assistant-daily-reports/blob/2328cf0813998db827e3b582ebe399c4c38abea5/src/skill.json#L99) in our sample skill. The central dialog node of interest here is the node titled "Quickstart morning status". This node conditions on the expression `$goal == \"quickstart_morning_status\"` intent implemented above. The `$goal` variable is used to capture the over-arching user goal, which can span multiple interactions. For example, if a user asks for the morning report and fails to present the product category of interest, he will be prompted for the missing information. His goal has not changed even though he needs to input additional information. If this condition is met, then we return the data visualization to the end user. 

   You will note that this dialog node implements [slot-filling](https://cloud.ibm.com/docs/assistant?topic=assistant-dialog-slots), a native WA feature that allows us to prompt for missing information before returning data to the user. In this sample, we prompt for the product category in case it missing. Please note that the [slots are conditional](https://github.com/IBM/supply-chain-assistant-daily-reports/blob/2328cf0813998db827e3b582ebe399c4c38abea5/src/skill.json#L475) in this sample, meaning that we check whether the product category is null before prompting for it. This becomes useful in cases where we prompt for multiple pieces of missing information in a series of requests.

   You will also note that we have enabled digressions both into and away from this dialog node. This will allow for fluid digressions in case the user changes topics.

_Layout templates_

The assistant is ready to respond with a specification of the layout templates that detail which UIHub layout and respective parameters it should take in order to provide a useful data visualizations to users. Here is where the Supply Chain Business Assistant expects your skill to follow a certain specification. Watson Assistant supports multiple native response types, e.g. text, image, options, where all of these are placed under `output.generic`. In this case, we want to use the `user_defined` response type that follows our specification of `sterling_layout_template_response`. This is an example from our sample skill. See below for more information on the user_defined response types which the Supply Chain Business Assistant supports.

        {
          "user_defined": {
            "sterling_layout_template_response": {
              "status": "OK",
              "uihub_layout_templates": [
                {
                  "id": "INVENTORY_FOR_SKU_AT_LOCATION_LAYOUT_TEMPLATE",
                  "size": "small",
                  "parameters": {
                    "category": " $category_name.value ?>"
                  }
                },
                {
                  "id": "INVENTORY_FOR_SKU_AT_LOCATION_VIEW_ALL_LAYOUT_TEMPLATE",
                  "size": "large",
                  "parameters": {
                     "category": " $category_name.value ?>"
                }
              }
            ]
         }
      },
      "response_type": "user_defined"
    }

With these few steps, you have successfully built a custom skill that integrates with the Supply Chain Business Assistant. Your custom skill recognizes novel natural language phrases to provide useful information to your business users. You may have noticed that, with the exception of the `sterling_layout_template_response`, everything else in this guide comes right out of Watson Assistant itself. This means that, as long as you are familiar with the underlying Watson Assistant technology, it should be straight forward to build new skills on top of our platform.

For further guidelines on how to build skills, see our [skill development guidelines](https://github.com/IBM/intelligence-suite/wiki/Supply-chain-assistant-development-guidelines).

## How to register skills

After your Watson Assistant skill is registered, it will actively respond to messages from the webchat within the Supply Chain Intelligence Suite. The Sterling Assistant team will communicate back to you through a secured channel with the credentials to use to generate a JSON Web Token for testing and development.

To register your skill with the Supply Chain Business Assistant, [contact IBM support](https://www.ibm.com/docs/en/SSS9AV2/topics/q_contact_support.html) to set up the configuration.

Provide the following information:

- InfoHub tenant ID: The Supply Chain Intelligence Suite data platform tenant that is associated with the account.
- Assistant name: A short name for the skill.
- Assistant URL: The URL associated with the assistant that contains the new skill. You can obtain this URL in your Assistant settings.
- API key: The API key that is associated to your Watson Assistant service instance. For more information about how to get your assistant API key, see [Working with your assistant](https://cloud.ibm.com/docs/assistant?topic=assistant-assistant-settings).


## Related Topics

   - [Extending the suite](https://github.com/IBM/intelligence-suite/wiki#extending-the-intelligence-suite)
   - [Supply Chain Business Assistant skill protocols](https://github.com/IBM/intelligence-suite/wiki/Supply-chain-assistant-protocols)
   - [Named Entity Recognition](https://github.com/IBM/intelligence-suite/wiki/Named-entity-recognition)


#### Parent topic:  
  -  [Solution guide](https://github.com/IBM/intelligence-suite/wiki)