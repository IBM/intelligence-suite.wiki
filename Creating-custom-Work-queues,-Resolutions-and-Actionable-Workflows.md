# Overview
A work queue consists of a list of potential issues that users can easily review, assign, and address. These issues are automatically identified and prioritized by the platform based on configuration by your organization administrator during onboarding, and can be updated as needed. When you star a work queue, it appears on the Overview tab of the Dashboard so that you can easily access it. 

More information about how to use work queues as a general user can be found in the [knowledge center](https://www.ibm.com/docs/en/scis?topic=tower-work-queues).

In addition to the sample work queues provided to you with Supply Chain Intelligence Suite Control Tower and Transparent Supply applications, you **can also create your own custom** work queues, resolutions and actionable workflows.  Each section below will guide you through how to extend the suite to meet your custom business requirements.


# Creating custom Work Queues
The sample work queues that come with the suite are there to get you started.  You can customize the samples, copy them or create your own custom work queues from scratch.   Work queues can be customized using the [APIs in developer.ibm.com](https://developer.ibm.com/apis/catalog/scintellsuite--supply-chain-intelligence-suite/api/API--scintellsuite--data-management/#createWorkQueue), where you will see API documentation to view, create, update and delete your work queues.

---------

<img width="53" alt="image" src="https://user-images.githubusercontent.com/101208896/157319704-af1925cb-38ff-41ef-8783-e29b08aaf915.png"> In addition to using the developer APIs to build your work queues you will soon also be able to build and maintain them through a new graphical user interface. 

<img width="1273" alt="image" src="https://user-images.githubusercontent.com/101208896/157302037-3b736766-76ef-4fc6-88c0-0c5c5eb11590.png">


# Creating custom Resolutions

The sample resolutions that come with the suite are there to get you started.  You can customize the samples, copy them or create your own custom resolutions from scratch.   Resolutions (also referred to as Action Definitions in the APIs) can be customized using the [APIs in developer.ibm.com](https://developer.ibm.com/apis/catalog/scintellsuite--supply-chain-intelligence-suite/api/API--scintellsuite--data-management#addAction), where you will see API documentation to view, create, update and delete your resolutions.

---------

<img width="53" alt="image" src="https://user-images.githubusercontent.com/101208896/157319704-af1925cb-38ff-41ef-8783-e29b08aaf915.png"> In addition to using the developer APIs to build your resolutions you will soon also be able to build and maintain them through a new graphical user interface.

<img width="1266" alt="image" src="https://user-images.githubusercontent.com/101208896/157302814-81af6d18-21af-49e2-a35a-4b2f500ad847.png">


# Creating custom Actionable Workflows

The sample resolutions that come with the suite are "best practice documentation" resolutions that provide your general users step by step instructions on how to resolve an issue in the work queue.  Any resolution can also easily be enabled as an actionable workflow using [IBM Business Automation Workflow](https://www.ibm.com/products/business-automation-workflow).  

Sample workflows are available to help you get started.  You can use these samples as is, or create your own custom workflows and automate any of your resolutions.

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

<img width="53" alt="image" src="https://user-images.githubusercontent.com/101208896/157319704-af1925cb-38ff-41ef-8783-e29b08aaf915.png"> In addition to using the developer APIs to enable actionable workflows, will soon also be able to enable them through a new graphical user interface.

<img width="1146" alt="image" src="https://user-images.githubusercontent.com/101208896/157317133-c3d4d65e-2bf7-47ca-94d7-f185e84c2d6b.png">


 
# Creating custom Research Assistant experience
Coming soon