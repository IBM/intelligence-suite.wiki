# Guidelines for building skills

Before you build skills that integrate into the Supply Chain Business Assistant, review the following guidelines and suggestions. You are integrating your skills into a system that includes other skills that are implemented by IBM. Consider following these guidelines to provide a consistent response pattern and user experience when someone asks the Supply Chain Business Assistant a question or request.

 _Avoiding natural language conflicts_
 
  If you try to implement natural language support for a type of input that is already supported out-of-the-box by the Supply Chain Business Assistant, this will naturally lead to overlap and confusion within the system as to which skill should handle such an input. Before adding natural language support, ask yourself whether this question is already handled by one of our standard out-of-the-box skills. Please see our documented list of [supported questions](https://www.ibm.com/docs/en/scis?topic=tower-supply-chain-assistant). Another good way to avoid such overlap is to utilize the native Watson Assistant [irrelevance detection](https://cloud.ibm.com/docs/assistant?topic=assistant-irrelevance-detection#irrelevance-detection-enable) which utlizes _counter examples_. Counter examples are an explicit means of telling your skill which questions it should deem as irrelevant to its domain. It is recommended to place the standard Supply Chain Business Assistant questions as counter-examples so that your skill does not attempt to respond to those questions. Conversely, if you notice that the Supply Chain Business Assistant attempts to respond to questions which your skill should handle, then you may raise an enhancement request with us, where we will evaluate the language conflict on a case-by-case basis.

_Structuring skill business domains_

In the Supply Chain Business Assistant, you have freedom to oscilate between two extremes. One extreme is to place each business use case in a single monolithic skill, and another extreme is to place each use case in a separate independent skill. The question arises as to the best practice for modeling the domain of a single skill. Our recommendation is that, as you start to build out the initial capabilities of your custom skill, it is natural to start with a single skill, and, only after you have modeled enough capabilities, does it then makes sense to organize these capabilities around a  sub-class of business issues. To give an example, order fulfillment represents one class of business issues, supply assurance represents another, and inventory availability yet another. The benefits of a modular skill modeling is that, first, it prevents a single skill from becoming too large to manage, and, secondly, it promotes an ability to have fine-grain management of specific capabilities, e.g. you may wish to unplug the order fulfillment skill temporarily in one of your tenants while still preserving the other skills or you may wish to have different release cycles for the different skills.

_Goal-based dialog_

When a digression or clarification dialog is underway, your skill might need to remember which user request was entered at the start of a sequence. One pattern for capturing this information is to map the recognized user intent to a goal variable, and push that goal onto the stack of open items in the session context. The sample implements a simple pattern where each intent name is mapped to a goal with the identical name. However, other patterns are possible depending on the complexity of the user tasks your skill supports. Each time the user’s goal is completed, the open goal label is removed from the context variable. The key difference between a goal and an intent is that a goal can span multiple user-interactions, e.g. if the user neeeds to provide missing information or to complete a form; by contrast, an intent is designed to help classify user input on every single interaction (hence it cannot span mutliple interactions unless it is persisted in some form ofession context). This is why you will view our samples as making heavy use of the `$goal` context variable.


_Handling disambiguation_

In the Supply Chain Business Assistant, language disambiguation may arise in two ways. First, disambiguation may arise between two independent skills that try to respond positively to a given input, e.g. Order Fulfillment and Supply Assurance both try to return an "OK" status. Second, disambiguation may arise within a single skill, if that skill has native Watson Assistant disambiguation enabled and multiple intents within the skill try to classify the input. In both cases, our system will auto-derive a label to display in the disambiguation prompt from the _external node name_ found on the dialog nodes of interest. This implies two things for your skill. 
      
1. If your skill uses native disambiguation, it must have the following settings. Note that the display label should come from the external node name not the dialog node name. You must select this explicitly as it is not a default setting.

   - dismabiguation message: "Did you mean:"
   - anything else: "None of the above"
   - Maximum number of suggestions: 5
   - Text to display disambiguation: "External node name"
   
2. Ensure that all nodes that might participate in disambiguation (typically the nodes which fulfill a user's goal) should have an external node name defined in their dialog node setting. Typically the external node name and the dialog node name will be the same, and they will both be defined with respect to the goal that is being served. For example, if dialog node has condition `$goal == \"expired_inventory\"`, then a suitable external node name would be "expired inventory". Additionally, any nodes which you know should not appear in disambiguation scenario should explictly opt out of disambiguation within their dialog node settings.

_Slot filling prompts_

You might encounter situations where the assistant can recognize the intent in the question, but your widget requires additional information to respond. When you define dialog nodes, you can check for conditions or variables with slot-filling. When adding slots, you can provide a If not present, ask message. IBM skills start with the phrase "I'll need more information to search". You might want to use the same phrase to provide a consistent user experience.


_Handling digressions_

Whenever a user provides an input to Watson Assistant, you will want to pass that user’s input to the Named Entity Recognition service to ensure that your skill is aware of any business entities that may help it respond. To support this in conjunction with slot-filling and contextual multi-turn conversations, we recommend three things:

1. Define the webhook call that starts the Sterling Named Entity Recognition service in a dedicated dialog node that is run each time the dialog tree is entered. See the pattern for this in Using the Named entity recognition API.

2. Store any relevant and recognized entities in context. For example, perhaps the user entered the product name in one interaction and, in the next interaction, he intends to provide also the location name. We want to store the product name in a context variable to ensure that we still remember it when the second interaction completes.

3. Set the digressions option for this dialog node to ‘This node can digress away’. This option is found under the ‘Customize’ cog. It instructs Watson Assistant to begin at the start of the dialog tree when it's processing each new user input, including the user’s next input text after a prompt for missing information.

_Text responses_

When your custom skill recognizes the intent of the user's request, it returns a response in the form of a layout that can display data in a table. Introduce the layout with a simple text phrase that restates what the user asked for. Introductory phrases helps users contextualize the information when they are scrolling to it later and can often help users realize when the system did not completely understand the question