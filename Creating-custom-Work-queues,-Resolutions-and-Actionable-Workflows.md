## Overview
A work queue consists of a list of potential issues that users can easily review, assign, and address. These issues are automatically identified and prioritized by the platform based on configuration by your organization administrator during onboarding, and can be updated as needed. When you star a work queue, it appears on the Overview tab of the Dashboard so that you can easily access it. 

For more information about how to use work queues as a general user, see the [Work queues](https://www.ibm.com/docs/en/scis?topic=tower-work-queues) topic in the IBM Documentation site.

Sample work queues, resolutions, and actionable workflows are provided as starting points. You can extend and customize the samples or create new ones to pinpoint and address custom business needs. Each of the following sections describes how to extend the suite to meet your custom business requirements.

## Creating custom work queues
Sample work queues are provided as starting points for you to customize and build upon.  You can customize the samples, copy them or create your own custom work queues from scratch.   You can also create your own custom work queues. For more information about creating, updating, and deleting work queues via API, see [IBM API Hub](https://developer.ibm.com/apis/catalog/scintellsuite--supply-chain-intelligence-suite/api/API--scintellsuite--data-management/#createWorkQueue).

---------

<img width="53" alt="image" src="https://user-images.githubusercontent.com/101208896/157319704-af1925cb-38ff-41ef-8783-e29b08aaf915.png"> In addition to using the developer APIs to create and maintain your work queues, you'll also soon be able to build and customize them directly in the Supply Chain Intelligence Suite.

<img width="1273" alt="image" src="https://user-images.githubusercontent.com/101208896/157302037-3b736766-76ef-4fc6-88c0-0c5c5eb11590.png">


## Creating custom resolutions

Sample resolutions are provided as starting points for you to customize and build upon. You can also create your own custom resolutions. For more information about creating, updating, and deleting resolutions via API, see [IBM API Hub](https://developer.ibm.com/apis/catalog/scintellsuite--supply-chain-intelligence-suite/api/API--scintellsuite--data-management#addAction). Note: Resolutions are also referred to as Action Definitions in the APIs.

---------

<img width="53" alt="image" src="https://user-images.githubusercontent.com/101208896/157319704-af1925cb-38ff-41ef-8783-e29b08aaf915.png"> In addition to using the developer APIs to create and maintain your resolutions, you'll also soon be able to build and customize them directly in the Supply Chain Intelligence Suite.

<img width="1266" alt="image" src="https://user-images.githubusercontent.com/101208896/157302814-81af6d18-21af-49e2-a35a-4b2f500ad847.png">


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

<img width="1146" alt="image" src="https://user-images.githubusercontent.com/101208896/157317133-c3d4d65e-2bf7-47ca-94d7-f185e84c2d6b.png">


 
## Creating custom research assistant experience
Coming soon

#### Parent topic:  
  -  [Solution Guide](https://github.com/IBM/intelligence-suite/wiki/Solution-Guide:-Supply-Chain-Intelligence-Suite)