A work queue consists of a list of potential issues that users can easily review, assign, and address. These issues are automatically identified and prioritized by the platform based on configuration by your organization administrator during onboarding, and can be updated as needed. 

Resolutions are provided to guide users in bringing issues to closure. There are two types of resolutions: best practice recommendations and actionable workflows. Both resolution types contain information about each step that is required to complete a resolution, but actionable workflows allow you and other users in your organization to take action directly within the Supply Chain Intelligence Suite. Sample best practice resolutions are provided as starting points. You can extend and customize the samples or create new resolutions to address custom business needs. 

For more information about how to use actionable workflows as a general user, see the [Actionable workflows](https://www.ibm.com/docs/en/scis?topic=tower-work-queues#workqueues__actionable_workflows) topic in the IBM Documentation site.

 

## Creating custom actionable workflows
There are two types of resolutions: best practice recommendations and actionable workflows. Both resolution types contain information about each step that is required to complete a resolution, but actionable workflows allow you and other users in your organization to take action directly within the Supply Chain Intelligence Suite. Sample best practice resolutions are provided as starting points. You can extend and customize the samples or create new resolutions to address custom business needs. 

Any resolution can also easily be converted to an actionable workflow using [IBM Business Automation Workflow](https://www.ibm.com/products/business-automation-workflow). Sample workflows are also available to help you get started. You can use these samples as is, or create your own custom workflows.

Table 1. Sample actionable workflows

Sample asset | Project link | Description
---------- | ----------- | ------------- 
Transfer inventory | [supply-chain-workflow-transfer-inventory]() | This project contains the Transfer Inventory workflow sample. The sample guides your supply chain through an at-risk inventory replenishment by transferring inventory from an alternative location.
Place new order | [supply-chain-workflow-place-order]() | This project contains the Place New Order workflow sample. The sample guides your supply chain through an at-risk inventory replenishment by placing a new order.

---------
A workflow toolkit is also available for you to download and install. This toolkit will allow your IBM Business Automation Workflow engine to communicate with your Supply Chain Intelligence Suite organization.

Table 2. Supply Chain Workflow toolkit

Sample asset | Project link | Description
---------- | ----------- | ------------- 
Supply Chain Workflow toolkit | [supply-chain-workflow-toolkit](https://www.ibm.com/links?url=https%3A%2F%2Fgithub.com%2FIBM%2Fsupply-chain-workflow-toolkit) | The Supply Chain Workflow toolkit is a library of components that you upload into IBM Business Automation Workflow that enables you to work with the sample assets.

---------
Once you create a workflow in [IBM Business Automation Workflow](https://www.ibm.com/products/business-automation-workflow), you can then select them as the actionable workflow in any of your resolutions.  

If you created your own custom resolution, this can be done use the following developer APIs:
* Set the externalWorkflowDefintion and externalWorkflowDefinitionParams fields using the [update action definition](https://developer.ibm.com/apis/catalog/scintellsuite--supply-chain-intelligence-suite/api/API--scintellsuite--data-management#updateActionField) API.

If you instead want to use a custom workflow with one of the sample IBM resolutions, this can be done use the following developer APIs:
* Set the externalWorkflowDefintion and externalWorkflowDefinitionParams fields using the [rule overrides](https://developer.ibm.com/apis/catalog/scintellsuite--supply-chain-intelligence-suite/api/API--scintellsuite--data-rules#createRuleOverride) API.

Example value for externalWorkflowDefinition:
```
{
  "id": "70c0ec9c-cd1f-459b-8a37-f5d52eb3784f",
  "type": "ExternalWorkflowDefinition"
}
```

Example field value for externalWorkflowDefinitionParams:
```
[
  {
    "name": "container",
    "value": "container123"
  },
  {
    "name": "model",
    "value": "model123"
  }
]
```

---------

<img width="53" alt="image" src="https://user-images.githubusercontent.com/101208896/157319704-af1925cb-38ff-41ef-8783-e29b08aaf915.png"> In addition to using the developer APIs to enable actionable workflows, you'll also soon be able to build and customize them directly in the Supply Chain Intelligence Suite.

<img width="1097" alt="image" src="https://user-images.githubusercontent.com/101208896/160241643-e6467b60-be02-45df-ac9e-def296f1b63a.png">

 

## Related Topics

   - [Extending and creating custom resolutions](https://github.com/IBM/intelligence-suite/wiki/Extending-and-creating-custom-resolutions:-Supply-Chain-Intelligence-Suite)

     Sample resolutions are provided as starting points for you to customize and build upon. You can also create your own custom resolutions.

   - [Extending and creating a custom research assistant experience](https://github.com/IBM/intelligence-suite/wiki/Extending-and-creating-a-custom-research-assistant-experience:-Supply-Chain-Intelligence-Suite)

      The Watson Research Assistant is a resource that can help you resolve work items in your work queues. You can build your own dialog skills and have the assistant support your skills, so that the assistant can answer questions or requests that are specific to your business needs.


#### Parent topic:  
   -  [Extending and creating custom work queues](https://github.com/IBM/intelligence-suite/wiki/Extending-and-creating-custom-work-queues:-Supply-Chain-Intelligence-Suite)

