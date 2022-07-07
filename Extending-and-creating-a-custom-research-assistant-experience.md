A work queue consists of a list of potential issues that users can easily review, assign, and address. These issues are automatically identified and prioritized by the platform based on configuration by your organization administrator during onboarding, and can be updated as needed. When you star a work queue, it appears on the Overview tab of the Dashboard so that you can easily access it.

Watson research assistant is a resource that can help you resolve work items in your work queues. You can build your own dialog skills and have the assistant support your skills, so that the assistant can answer questions or requests that are specific to your business needs.

## Extending a creating custom research assistant experience

Sample assistant skills are provided as starting points for you to customize and build upon. You can customize the samples, copy them or create your own custom skills from scratch.

***

## Learn how to build a Watson assistant skill for Supply chain assistant

Learn how to build a Watson Assistant (WA) skill for the Supply Chain Assistant that helps you research issues within your work queues.


***

### Before you begin

This background material is needed to start:
- You need to have an IBM Cloud account that is subscribed to an IBM Watson Assistant service. To subscribe to a plan, see [Watson Assistant](https://www.ibm.com/cloud/watson-assistant).
- Ensure that you are familiar with the Watson Assistant programming model. To read about the programming model, see the [Watson Assistant documentation](https://cloud.ibm.com/docs/assistant?topic=assistant-skill-dialog-add), including specific features:
    - The [v2 message api interface](https://cloud.ibm.com/apidocs/assistant-v2#message), including the request and response body interfaces
    - [Slots](https://cloud.ibm.com/docs/assistant?topic=assistant-tutorial-slots) and related [complex slot features](https://cloud.ibm.com/docs/assistant?topic=assistant-tutorial-slots-complex).
    - The [expression languages](https://cloud.ibm.com/docs/assistant?topic=assistant-dialog-methods#dialog-methods-evaluation-syntax) that are related to JSON Objects and JSON Arrays.
- Consider reading the following guidelines before you build a skill for the Supply Chain Assistant, [guidelines for building skills](https://ibmdocs-test.mybluemix.net/docs/en/SCIS_test/topics/r_ai_designguide.html) and [implementing platform-specific skill protocols](https://ibmdocs-test.mybluemix.net/docs/en/SCIS_test?topic=assistant-implementing-skill-interface).
- This documentation works in parallel with the [sample work queue research skill](https://github.com/IBM/supply-chain-assistant-work-queue-research). This sample is designed around a work queue titled "inventory above upper threshold". Download and upload this skill into your own WA instance to survey its implementation before you start.


### About section

The Supply Chain Assistant is a WA web chat client that registers multiple skills, some of which are research skills. Research skills are designed to provide contextual information to business users as they work through issues in their organization's work queues. 

Contextual information is provided in the form of bookmarks. A bookmark is a set of guiding questions that help users toward a business resolution. These bookmarks are surfaced to business users through automatic-slot-filling. Automatic-slot-filling is a feature that automatically captures surrounding contextual information that is associated with a work item, for example, the associated part number or location ID.

The following guide provides a walk-through on how to build a Watson Assistant dialog skill that uses bookmarks, automated slot-filling, and other features. 

Assume you made a new work queue called "inventory above upper threshold." You want to show contextual business information to users in the form of bookmarks to help guide them toward an appropriate resolution. Begin by identifying a set of natural language questions to be represented as bookmarks. Naturally, you want questions that Supply chain assistant already supports. You also want these questions to be relevant to the work queue.


### How Supply chain assistant works

1. The Supply Chain Assistant understands that it is in the context of work item resolution. As a result, the web chat client sends over an initial message with the following intent and text value encoded:
    ```
    {
      "intent": "get_research".
      "text": "help me find research for work queue inventory above upper threshold"
    }
    ```

2. One of the research skills that are registered within the Supply chain assistant recognizes the intent `#get_research` and the `@work_queue:inventory above upper threshold`. It wants to return bookmarks. However, it needs additional information to be interpolated within the bookmarks themselves. For example, it needs the product name or the location name that is associated with the work item.

3. The research skill requests the missing information that it needs from the client; it specifies that it wants this information to be passed automatically, by using the automated-slot-filling feature.

4. The web chat client automatically passes back the requested information in a natural language text, which contains the requested values, for example "location.locationName LightTree Plant 1 product.name N95 masks".

5. The research skill detects the business entities "LightTree Plant 1" and "N95 masks." It uses those values to return the bookmarks.

6. The bookmarks are displayed in the client. Users can now research.



### How to build a research skill

1. Intents. Create an intent named `#get_research` to recognize incoming requests. Now, add unique examples that capture these requests in natural language, for example "help me find research for work queue inventory above upper threshold." See [intent training data](https://github.com/IBM/supply-chain-assistant-work-queue-research/blob/dab59f0be1a7ef2729fd301a6f46897320e0f173/src/skill.json#L5) "sample work queue research skill" for more examples.

2. Work queue entities. Add an entity named `@work_queue` to recognize the references to the different work queues that your skill intends to support. You can add synonyms to capture both the display name and the logical names that represent a work queue. See [work queue entity definition](https://github.com/IBM/supply-chain-assistant-work-queue-research/blob/dab59f0be1a7ef2729fd301a6f46897320e0f173/src/skill.json#L70) within sample skill. In this sample you intend to support one type of work queue, for example, "inventory above upper threshold". This entry contains a synonym for the logical named of the work queue "inventoryAboveUpperThreshold". In summary, you have one entity type `@work_queue` with one entity value "inventory above upper threshold" with one synonym "inventoryAboveUpperThreshold". To extend your research skill to support more work queues, add extra entity values with their respective synonyms.

3. Business entities. In addition to work queue entities, which are represented as local WA entities, your skill can recognize your Infohub business data as entities, such as part numbers and location IDs. To enable your skill to recognize these entities, you need to configure a webhook within your skill that uses the [named entity recognition (NER) API](https://developer.ibm.com/apis/catalog/scintellsuite--supply-chain-intelligence-suite/api/API--scintellsuite--named-entities-recognition-service/#post998085110). NER gives a means of identifying Infohub business entities present in natural language. Sample skill illustrates the webhook configuration [here](https://github.com/IBM/supply-chain-assistant-work-queue-research/blob/dab59f0be1a7ef2729fd301a6f46897320e0f173/src/skill.json#L92). For more information, see [configuring the webhook](https://ibmdocs-test.mybluemix.net/docs/en/SCIS_test/topics/r_ai_ner.html#ner__configurewebhook).

4. Dialog nodes. Now that your skill can recognize intents and entities, you want to develop the dialog nodes that enable your skill to return bookmarks under the appropriate conditions. There exist multiple ways to encode a dialog tree with Watson Assistant, but [one approved paradigm](https://github.com/IBM/supply-chain-assistant-work-queue-research/blob/dab59f0be1a7ef2729fd301a6f46897320e0f173/src/skill.json#L108) is illustrated in the sample skill. The central dialog node of interest is the node that is titled "research for inventory above upper threshold". It conditions on two factors. First, that the `#get_research` intent is signaled and second, that the relevant work queue is detected `$work_queue == "inventory above upper threshold"`. It is important to condition on these two requirements. If skipped, your skill returns bookmarks when it was not intended to do so. For example, when another work queue that is outside of your skill's scope is requested. Notice that this dialog node (or more specifically, one of its children) returns the bookmarks that are relevant to this work queue. In general, you can have a one-to-one mapping between a work queue and the bookmarks that correspond to that work queue. It is possible to serve multiple work queues with the same set of bookmarks. Lastly, regarding this dialog node, the digression setting is enabled for digressing both "away" and "into" the dialog node. This feature allows for a fluid experience conversation as it handles digressions.

5. Bookmarks. Bookmarks are a means of context-sensitive help in the form of pre-defined business questions that are relevant to a work queue. These predefined questions are the exact same language questions that you can ask the Supply Chain Assistant in a one-to-one chat experience. However, the advantages of the bookmarks are that they are contextual. Bookmarks automatically contain the business entities relevant to a work item. For example, the specific part number or the specific location ID related on this work item. You can use any of the [existing supply chain questions](https://www.ibm.com/docs/en/scis?topic=tower-supply-chain-assistant) as part of your bookmarks. 

    Bookmarks are encoded as part of your skill's response, represented as a `user_defined` structure within the skill's `output.generic` responses. 
    
    This example is a sample skill. Notice that the `user_defined` response is the [second element](https://github.com/IBM/supply-chain-assistant-work-queue-research/blob/dab59f0be1a7ef2729fd301a6f46897320e0f173/src/skill.json#L669) under `output.generic` in the sample but the order does not matter.

        ```
        {
                "user_defined": {
                  "sterling_bookmark_response": {
                    "name": "bookmarks",
                    "title": "",
                    "status": "OK",
                    "bookmarks": [
                      {
                        "label": "Check inventory approaching out of stock",
                        "value": {
                          "input": {
                            "text": "show inventory approaching out of stock for product $product"
                          }
                        }
                      },
                      {
                        "label": "Check unscheduled sales orders",
                        "value": {
                          "input": {
                            "text": "show me sales orders that are unscheduled"
                          }
                        }
                      }
                    ]
                  }
                },
                "response_type": "user_defined"
              }
        ```

    __Model__: the _sterling_bookmark_response_ data model uses the Watson Assistant _user_defined_ response object.
    | Attribute      | Type | Description |
    | ----------- | ----------- | ----------- |
    | name      | String       | Specifies to the client the type of _user_defined_ object. _Required to be "bookmarks"_. |
    | title   | String        | Used to group your bookmarks, similar to a Watson Assistant [_Option_ `title`](https://cloud.ibm.com/docs/assistant?topic=assistant-dialog-overview#dialog-overview-add-option). |
    | status   | String        | the response status conveyed to the Supply Chain Assistant. _Required to be "OK"_. |
    | bookmarks   | Array        | Array of individual bookmark objects. |

    __Model__: individual bookmark data model is modeled after Watson Assistant _Option_ response type object.
    | Attribute      | Type | Description |
    | ----------- | ----------- | ----------- |
    | label      | String       | The user-facing label for the bookmark. |
    | value  | Object        | An object that defines the message input to be sent to the assistant if the user selects the corresponding bookmark. |
    | input   | Object        | An input object that includes the input text. |
    | text   | String        | The text of the user input. This string cannot contain carriage return, newline, or tab characters. |

6. Automated Slots. Now, you might notice that the first bookmark (from step 5 of this list) encodes the text "show inventory approaching out of stock for product $product." Notice that it contains a contextual business entity `$product`. To obtain this entity, you need to request it from the web client. However, because that information is contextually available (it is present on the work item), you can automate the exchange for this information. Do this action through a feature called Automatic-slot-filling. Native slot filling with WA requires humans to input the wanted information before the slots can be filled, hence it can be thought of as a manual form of slot-filling. However, your skill can automate this protocol by returning a `user_defined` structure as part of it's response. This user_defined structure specifies that it wants slots to be filled automatically, and, furthermore, it specifies what specific information it wants to receive.

    Because your research skill is accessible from both a work item resolution context and general one-to-one chat context, you need to automate slot-filling only. You need to automate slot-filling in those contexts where it is supported, for example, the work item resolution context. The one-to-one chat context, by contrast, is not tied to any work item or business object to provide contextual information, so it does not support any automation that regards slot-filling. The way your skill knows which context supports automated slot-filling or not is through a supplied context variable. Your skill is supplied with a context variable `$supportsAutomaticSlotFilling` that indicates whether it is running in a context, which supports automated slot-filling or not. Hence, you need to condition this variable before you return a request for automated slot-filling.

    Your skill want to request additional information in an automated fashion. But how do you specify the information that you are interested in? It is important to consider that the research skill is accessed within the context of resolving a work item. The work item, as such, is associated with a business object, for example, a specific inventory object that is above upper threshold limits. You want your research skill to capture information from that specific business object, for example, the part number or the location ID that is associated with this inventory object. To request this information, your skill needs to specify the data paths of interest on that business object. For example, if you are interested in the location name that is associated with a particular inventory business object, you would specify `location.locationName` or, if you were interested in the product name that is associated with the inventory business object, you would specify `product.name.` The data paths here correspond the [InfoHub data model](https://github.com/IBM/intelligence-suite-data-platform/wiki/InfoHub-Data-Model-Introduction), so this feature does assume some familiarity with your business data model. 

    This example is a `user_defined` automated-slot-filling structure:
      ```
        {
            "name": "slot_filling_prompt",
            "slots": [
              "location.locationName",
              "product.name"
            ]
          },
          "response_type": "user_defined"
        }
      ```

    When the web client receives the `user_defined` structure, it responds with the information you requested, by posting another message to your skill. That message contains the data paths that you specified followed by the actual entity values. For instance, following the `user_defined` from your sample skill, it would post the message "location.locationName LightTree Plant 1 product.name N95 masks". Because your skill shows 'NER' enabled through its configured webhook, it is able to recognize the business entities "LightTree Plant 1" and "N95 masks," for example. Your skill now has all the information that it needs to return bookmarks, all of which is automated in a set of exchanges between your skill and the web client.

    __Model__: the _slot_filling_prompt_ data model uses the Watson Assistant _user_defined_ response object. Description of its attributes:
    |  Attribute | Type | Description |
    | --- | --- | ----- |
    | name | String | name of the user_defined structure. _Required to be "slot_filling_prompt"_. |
    | slots | Array | data paths to the business entities of interest |

7. Manual Slots. Your research skill is available in certain chat experiences, which do not bind any particular work item information and which do not support automation. As an example, consider a user on an SCIS dashboard page. The dashboard page itself does not bind any contextual information about any specific business object. It serves as a general view on all your business data. Your research skill can be started by users in such a context to provide relevant guidance under certain business situations. For example, consider the user is interested in inventory "above upper threshold" while they want to view a related dashboard. Such interactions need be initiated by the user through a natural language request such as "help me find research for work queue inventory above upper threshold". From this point, your skill needs to understand that it is operating in a context without automation, that is, `$supportsAutomaticSlotFilling` is set to false. Your skill needs to prompt the user for missing information through native slot-filling. Because the user must manually supply the information themselves, you can refer to this action as manual slot-filling. It is nothing more than the native slot-filling feature offered by WA.

    In the sample skill, you implement two entries for slot-filling. One for the [location name](https://github.com/IBM/supply-chain-assistant-work-queue-research/blob/dab59f0be1a7ef2729fd301a6f46897320e0f173/src/skill.json#L224) and one for the [product name](https://github.com/IBM/supply-chain-assistant-work-queue-research/blob/dab59f0be1a7ef2729fd301a6f46897320e0f173/src/skill.json#L172). You can use a conditional check when you implement slot-filling. For example, if you are missing the location entity, condition on `$location == null'. This action prevents excessive slot-filling for the entity, when it is already captured. In other words, because you slot-fill on multiple entities, you want to request information if a particular entity is not already defined.

    Unlike the work item resolution experience, in a general chat experience, you do not have support for bookmarks, for example. Instead, the same information is conveyed as native WA options. In other words, you are returning the same questions to help users resolve their issues. Those "returned questions" are now represented as native "options" structure instead of a custom "user_defined" structure. A few reasons explain this phenomenon. First, the work item resolution experience, provides a larger screen size, enabling bookmarks to be displayed more comfortably. The general chat experience is more restricted in size. Second, because options are a common and native construct in WA, making for a natural experience to users when they are in this setting.

    An example of the same bookmarks shown in step 6, only now rendered as options, is offered:

    ```
    {
      "title": "",
      "options": [
        {
          "label": "Check inventory approaching out of stock",
          "value": {
            "input": {
              "text": "show inventory approaching out of stock for product $product"
            }
          }
        },
        {
          "label": "Check unscheduled sales orders",
          "value": {
            "input": {
              "text": "show me sales orders that are unscheduled"
            }
          }
        }
      ],
      "response_type": "option"
    }
    ```

    However, because these bookmarks are represented as native options, you don't have an explicit way to denote the `status` of the response like you did in the user-defined `sterling_bookmarks_response.status`. For this reason, you need to supply an extra user_defined structure to specify that your options are in an "OK" status.

    ```
    {
      "user_defined": {
        "sterling_status_response": {
          "status": "OK"
        }
      },
      "response_type": "user_defined"
    }
    ```

8. Greetings. If your skill is chosen by the system to return bookmarks, then your skill is providing a text response to the user that indicates it found helpful research. For example, your skill responds with "Review the details in each option to select a suitable resolution for this work item.<br/>Need help? Ask me a question.". However, consider one nuance: the work item research context. Your skill's response also serves as the first message in the chat history, and, it is a common protocol in all chat experiences to provide an initial greeting to the user. Your skill can detect whether it supplies a greeting by conditioning on the context variable `$supportsCustomGreeting`. This variable is called "custom greeting" because in all other situations that your system supplies a standard greeting. If you detect that `$supportsCustomGreeting` is true, then you might want to append a greeting to your skill's response. This greeting can even refer to the user's "given username" by referring to another context variable `$user_name`. Capturing the `$user_name` in your greeting makes it more personal, so consider following this protocol. [See here](https://github.com/IBM/supply-chain-assistant-work-queue-research/blob/dab59f0be1a7ef2729fd301a6f46897320e0f173/src/skill.json#L701) for an example.



### Summary
In this tutorial you created a dialog skill that returns bookmarks response type and uses automatic-slot-filling to fill missing context variables in the Research assistant. In addition, you supported this skill in the Supply Chain Assistant by adding conditional responses to substitute _bookmarks_ through _Option_ response type and automatic-slot-filling through default Watson assistant slots. If you choose to support your skill in the Research assistant rather than both assistants, disregard steps 7 and 9. 
  


### Next Steps

Now that you understand how to build your own research skill, you want to register your research skill into your organizations environment to try them out. For more information about this subject, see [Registering your skill with Supply Chain Business Assistant](https://ibmdocs-test.mybluemix.net/docs/en/SCIS_test?topic=assistant-registering-your-skills-supply-chain-business).

***

## Related Topics
* [Extending and creating custom resolutions](https://github.com/IBM/intelligence-suite/wiki/Extending-and-creating-custom-resolutions)

Sample resolutions are provided as starting points for you to customize and build upon. You can also create your own custom resolutions.

* [Extending and creating custom actionable workflows](https://github.com/IBM/intelligence-suite/wiki/Extending-and-creating-custom-actionable-workflows)

There are two types of resolutions: best practice recommendations and actionable workflows. Both resolution types contain information about each step that is required to complete a resolution, but actionable workflows allow you and other users in your organization to take action directly within the Intelligence Suite. Sample best practice resolutions are provided as starting points. You can extend and customize the samples or create new resolutions to address custom business needs. 

## Parent topic:
[Extending and creating custom work queues](https://github.com/IBM/intelligence-suite/wiki/Extending-and-creating-custom-work-queues)
[Solution guide home](https://github.com/IBM/intelligence-suite/wiki/)


***

[Solution guide home](https://github.com/IBM/intelligence-suite/wiki/)

***

