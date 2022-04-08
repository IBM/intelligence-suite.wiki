A work queue consists of a list of potential issues that users can easily review, assign, and address. These issues are automatically identified and prioritized by the platform based on configuration by your organization administrator during onboarding, and can be updated as needed. 

Resolutions are provided to guide users in bringing issues to closure. Sample work queues, resolutions, and actionable workflows are provided as starting points. You can extend and customize the samples or create new ones to pinpoint and address custom business needs. 

For more information about how to use resolutions as a general user, see the [Resolutions](https://www.ibm.com/docs/en/scis?topic=tower-work-queues#workqueues__resolutions) topic in the IBM Documentation site.

Sample resolutions are provided as starting points for you to customize and build upon. You can also create your own custom resolutions. For more information about creating, updating, and deleting resolutions via API, see [IBM API Hub](https://developer.ibm.com/apis/catalog/scintellsuite--supply-chain-intelligence-suite/api/API--scintellsuite--data-management#addAction). Note: Resolutions are also referred to as Action Definitions in the APIs.

---------

<img width="53" alt="image" src="https://user-images.githubusercontent.com/101208896/157319704-af1925cb-38ff-41ef-8783-e29b08aaf915.png"> In addition to using the developer APIs to create and maintain your resolutions, you'll also soon be able to build and customize them directly in the Intelligence Suite.

## Resolution Library

The resolution library contains a list of all your organization's resolutions. Resolutions with an **Active** status are visible to all members of your organization. Resolutions with a status of **Incomplete** or **Inactive** are only visible to organization administrators within the library.

   _Diagram 1: Listing your organization's resolutions_
   <img width="1499" alt="image" src="https://user-images.githubusercontent.com/101208896/162343192-261a95b4-33e3-41cd-adf1-5ae856b6133c.png">



   [> Next step (customizing existing resolutions)](https://github.com/IBM/intelligence-suite/wiki/Extending-and-creating-custom-resolutions/#customizing-existing-resolutions)

## Customizing existing resolutions

Click the name of an existing resolution to view its contents. If your organization does not own the resolution, you have limited edit access to it. You can make a copy of it to have full editing capabilities.

   _Diagram 2: Customizing an existing resolution_
   <img width="1500" alt="image" src="https://user-images.githubusercontent.com/101208896/162342318-c08d3403-6c35-4029-8d1f-80284376c38e.png">

   [> Next step (creating resolutions)](https://github.com/IBM/intelligence-suite/wiki/Extending-and-creating-custom-resolutions/#creating-resolutions)

## Creating resolutions

To create a resolution, you must define the resolution, configure its content, and then optionally assign actions.

To get started, click **New resolution** from the resolution library.

   _Diagram 3: Creating a new resolution_
   <img width="1501" alt="image" src="https://user-images.githubusercontent.com/101208896/162342412-f710f6d2-1d40-48cb-ba92-7c2650cd2e92.png">

   [> Next step (defining a resolution)](https://github.com/IBM/intelligence-suite/wiki/Extending-and-creating-custom-resolutions/#defining-a-resolution)


#### Defining a resolution

* Enter a name for the resolution that will be visible to general users in your organization. You can edit this later.

   _Diagram 4: Give your resolution a name_

   <img width="1496" alt="image" src="https://user-images.githubusercontent.com/101208896/162342452-3748c97f-a73d-4c04-9ebe-76a497f151d0.png">

* Review the logical name for reference. The logical name of the resolution uniquely identifies it in the system. This value is automatically generated based on the text that you enter in the name field.  You can change the logical name up until you save it for the first time. The logical name must be unique.

   _Diagram 5: Give your resolution a logical name_
   <img width="1500" alt="image" src="https://user-images.githubusercontent.com/101208896/162342502-d97fddcc-022f-40c6-8909-01c304da014a.png">

* Enter an evaluation factor for the resolution. This should include important information to help others evaluate its feasibility. For example, an estimated resolution time, cost, or the supplies required to complete it.

   _Diagram 6: Give a description that estimates the time, cost or supplies for the resolution_
   <img width="1500" alt="image" src="https://user-images.githubusercontent.com/101208896/162342572-6c1bc465-faba-46e4-a358-7a3baef7980c.png">

* Enter a description for the resolution to help supply chain analysts understand what it can be used for.

   _Diagram 7: _Describe the resolution to your users_
  
   <img width="1497" alt="image" src="https://user-images.githubusercontent.com/101208896/162342612-a6ba6847-1354-4a81-9abf-203fd288fea3.png">
   
* **Optional**: Activate the resolution by setting the toggle to **Active**. Activating a resolution makes it visible and available to others in your organization after you create it. Incomplete resolutions cannot be fully activated. If you deactivate a resolution that is currently active, it will no longer be available for others to use.


   _Diagram 8: Activate your resolution_
   <img width="1503" alt="image" src="https://user-images.githubusercontent.com/101208896/162342657-9c587a09-8639-4a90-9737-7d6c18640249.png">

   [> Next step (configuring the resolution content)](https://github.com/IBM/intelligence-suite/wiki/Extending-and-creating-custom-resolutions/#configuring-the-resolution-content)

#### Configuring the resolution content:

Add the steps for the resolution. Enter the contents of the resolution, either by:
* Using the **HTML editor** tab, which is a rich text editor that lets you type and format your content in an easy and convenient way. Or,
* Using the **HTML source** tab, which is a plain text HTML editor that lets you work directly with HTML to format your content.

   _Diagram 9: Provide your resolution content_
   <img width="1500" alt="image" src="https://user-images.githubusercontent.com/101208896/162342692-7720c85e-4e18-42be-85ea-526d6d643a9c.png">

   [> Next step (assigning actions)](https://github.com/IBM/intelligence-suite/wiki/Extending-and-creating-custom-resolutions/#optionally-assigning-actions)

#### Optionally, assigning actions:

1. Toggle **Connect workflow** to connect an actionable workflow to the resolution. Then, select the workflow tool to apply to the action and resolution. If you do not see your workflow tool listed, you can add it by using an API.
1. If you use IBM Business Automation Workflow, you need to provide the model and container IDs.

   _Diagram 10: Assign actions_
   <img width="1500" alt="image" src="https://user-images.githubusercontent.com/101208896/162342741-5593143e-1a0d-40e8-9db8-dfebb0366293.png">

Finally, click **Save** to save the resolution.

   _Diagram 11: Save your resolution_
   <img width="1498" alt="image" src="https://user-images.githubusercontent.com/101208896/162342771-b2f8b5c4-500e-4a86-846d-75676b5eadec.png">

Your work queue is now ready to be activated! Add it to you Work Queues and then go to the Work Queues section of the Intelligence Suite and test your resolution as a general user would use it.


## Related Topics

   - [Extending and creating custom actionable workflows](https://github.com/IBM/intelligence-suite/wiki/Extending-and-creating-custom-actionable-workflows)

     There are two types of resolutions: best practice recommendations and actionable workflows. Both resolution types contain information about each step that is required to complete a resolution, but actionable workflows allow you and other users in your organization to take action directly within the Intelligence Suite. Sample best practice resolutions are provided as starting points. You can extend and customize the samples or create new resolutions to address custom business needs. 

   - [Extending and creating a custom research assistant experience](https://github.com/IBM/intelligence-suite/wiki/Extending-and-creating-a-custom-research-assistant-experience)

      The Watson Research Assistant is a resource that can help you resolve work items in your work queues. You can build your own dialog skills and have the assistant support your skills, so that the assistant can answer questions or requests that are specific to your business needs.


#### Parent topic:  
  -  [Extending and creating custom work queues](https://github.com/IBM/intelligence-suite/wiki/Extending-and-creating-custom-work-queues)

