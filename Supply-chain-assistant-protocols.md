# Overview

The Supply Chain Business Assistant offers an extensible platform for building conversational AI. In order to integrate custom skills into our platform, it is important to be familiar with our skill communication protocols. As you will see, these protocols are built on top of native IBM Watson Assistant (WA) interfaces, particularly the [WA V2 message api](https://cloud.ibm.com/apidocs/assistant-v2#message).

## Assistant request protocol

The Supply Chain Business Assistant passes a specific set of context variables to your skill on every request. These values are passed using user_defined context, accessible from `input.context.skills['main skill'].user_defined` which follows the WA V2 messsage request interface. The table below captures the specification of each field. Your skill recieves these variables on each request and may take a corresponding action depending on a variable's values. For example, a research skill may capture a condition like `$supportsAutomaticSlotFilling == true` to automate slot-filling.

| Variable | Type | Description |
| ----------- | ------ | ----------- |
| `$integrations.chat.private.jwt` | String | JSON web token used to _authenticate_ into services like Named Entity Recogintion. Use this in your skill's webhook configuration for 'Authorization' header. |
| `$integrations.chat.private.tenant_id` | String | Infohub tenant assocaited used to _authenticate_ into services like Named Entity Recogintion. Use this in your skill's webhook configuration for 'X-IBM-Client-Id' header. |
| `$supportsBookmarks` | Boolean | Flag indicating whether the webchat client supports bookmarks. For example, this is set to `true` inside of the work item resolution context. |
| `$supportsAutomaticSlotFilling` | Boolean | Flag indicating whether the webchat client supports our automatic slot-filling protocol. For example, this is set to `true` inside of the work item resolution context. |
| `$supportsWideWidgetTemplate` | Boolean | Flag indicating whether the webchat client supports the large version of a specified layout template. |
| `$supportsCustomGreeting` | Boolean | Flag indicating whether a custom greeting may be provided for by your skill (assuming it is selected). |



## Assistant response protocol

The Supply Chain Business Assistant needs to be able to interpret responses from your skill. It does this by reading a set of `user_defined` response structures placed by your skill in `output.generic` which follows the WA V2 message response interface. The list of `user_defined` response structures are detailed below. Depending on the type of response your skill wants to provide, you will use a different structure.

_sterling_layout_template_response_

This response structure is used to return a set of layout templates, which facilitate data visualizations to the end users within the webchat client. Templates can be dedicated for both `small` or `large` rendering context, depending on the webchat client being used. Currently, our platform supports only UIhub based layout templates. Below is an example of this structure along with a specification of each field.

    
    "sterling_layout_template_response": {
        "status": "OK",
        "uihub_layout_templates": [
          {
            "id": "INVENTORY_FOR_SKU_AT_LOCATION_LAYOUT_TEMPLATE",
            "size": "small",
            "parameters": {
              "category": "<? $category_name.value ?>"
            }
          },
          {
            "id": "INVENTORY_FOR_SKU_AT_LOCATION_VIEW_ALL_LAYOUT_TEMPLATE",
            "size": "large",
            "parameters": {
              "category": "<? $category_name.value ?>"
            }
          }
        ]
      }
    }
    

  | Field | Type | Description |
  | ----------- | ------ | ----------- |
  | status | String | status of the response; set to "OK" in this structure |
  | uihub_layout_templates | Array | UIHub layout templates that implement data visualizations for the response |
  | uihub_layout_templates[].id | String | ID of the layout template to be displayed |
  | uihub_layout_templates[].size | String | either "small" for one-to-one web chat context or "large" for other rendering contexts, such as the work item resolution context. |
  | uihub_layout_templates[].parameters | Object | any parameters that the given layout (optionally) takes |

_sterling_bookmark_response_

This response structure is used to return a set of bookmarks that are used only in a research context, such as the work item research page. The bookmarks structure is designed largely from the WA native options response type. Below is an example of this structure along with a specification of each field.

    
      {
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
    

  | Field | Type | Description |
  | ----------- | ------ | ----------- |
  | name | String | name of the user_defined structure used by the client; set to "bookmarks" in this structure |
  | title | String | title to group a set of related bookmarks; see WA [option title](https://cloud.ibm.com/docs/assistant?topic=assistant-dialog-overview#dialog-overview-add-option) for direct analogy |
  | status | String | status of the response; set to "OK" in this structure |
  | bookmarks | Array | set of contextualized questions that facilitate research on a given business issue |
  | bookmarks[].label | String | label of the bookmark viewed in the web client |
  | bookmarks[].value.input.text | String | question sent back to the assistant when label is clicked |

_slot_filling_prompt_

This is response structure is used to return a request for automated slot-filling for client's which support it. This is often used by research skill's to dynamically prompt for additional information depending on the work queue they support. As opposed to native WA slot-filling, which requires the user to manually input missing information; automated slot-filling allows to the skill itself to specify the information it desires and to recieve that information automatically from the chat client in the form a subsequent request. Below is an example of this structure along with a specificiation of each field.

    
    {
      "name": "slot_filling_prompt",
      "slots": [
        "location.locationName",
        "product.name"
      ]
    }
    

  | Field | Type | Description |
  | ----------- | ------ | ----------- |
  | name | String | name of the user_defined structure used by the client; set to "slot_filling_prompt" in this structure |
  | slots | Array | set of paths on the business object which the webchat client is contextually aware of; these are data paths taken directly from the Infohub data model. For example, the Inventory data object supports a complex data path "product.name" |

_sterling_status_response_

This response structure is used to return the status of the skill when the skill has not completed the user's goal. The status may take on any of the values from the enumeration below besides "OK". Below is an example of this structure along with a specificiation of each field.

    
    {
      "sterling_status_response": {
        "status": "NOT_UNDERSTOOD"
      }
    }
    

  | Field | Type | Description |
  | ----------- | ------ | ----------- |
  | status | String | status of the response; see enumeration below |

_skill status enumeration_

As part of the response structures above, you may have noticed a field named `status` embedded within those structures. The Supply Chain Business Asssistant supports a pre-defined enumeration of status codes, detailed in the table below.

| Status |  Description |
| ----------- | ----------- |
| OK | indicates that the skill completed the user's goal. |
| CONTINUE_WITH_GOAL | indicates that the skill knows the user's goal but needs more information to complete it. Skill wants to continue toward completing the known goal. Note that this is automatically inferred in the case of slot-filling. |
| CONTINUE | indicates that the skill does not know the user's goal but has some contextual knowledge (like entities). Skill wants to continue toward discovering the user's goal. |
| NOT_UNDERSTOOD | indicates that the skill did not understand anything related to the user's input. |
| INTERNAL_ERROR | indicates that error occured, e.g. a 401 webhook error. |