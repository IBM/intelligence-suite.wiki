A work queue consists of a list of potential issues that users can easily review, assign, and address. These issues are automatically identified and prioritized by the platform based on configuration by your organization administrator during onboarding, and can be updated as needed. When you star a work queue, it appears on the Overview tab of the Dashboard so that you can easily access it. 

For more information about how to use work queues as a general user, see the [Work queues](https://www.ibm.com/docs/en/scis?topic=tower-work-queues) topic in the IBM Documentation site.

Sample work queues, resolutions, and actionable workflows are provided as starting points. You can extend and customize the samples or create new ones to pinpoint and address custom business needs. The following section describes how to extend the suite to meet your custom business requirements.

For more information about creating, updating, and deleting work queues via API, see [IBM API Hub](https://developer.ibm.com/apis/catalog/scintellsuite--supply-chain-intelligence-suite/api/API--scintellsuite--data-management/#createWorkQueue).

---------

<img width="53" alt="image" src="https://user-images.githubusercontent.com/101208896/157319704-af1925cb-38ff-41ef-8783-e29b08aaf915.png"> In addition to using the developer APIs to create and maintain your work queues, you'll also soon be able to build and customize them directly in the Intelligence Suite.

## Work queue library

The work queue library contains a list of all your organization's work queues.  Work queues with an **Active** status are visible to all members of your organization.  Work queues with the status of **Incomplete** or **Inactive** are only visible to organization administrators with Builder and Administrator roles.

   _Diagram 1: Listing your organization's work queues_
   <img width="1494" alt="image" src="https://user-images.githubusercontent.com/101208896/162286262-bb19c657-dcca-4f86-a890-0315b29179a9.png">

   [> Next step (customizing existing work queues)](https://github.com/IBM/intelligence-suite/wiki/Extending-and-creating-custom-work-queues/#customizing-existing-work-queues)

## Customizing existing work queues

Click the name of an existing work queue to view its contents.  If your organization does not own the work queue, you have limited edit access to it.  You can make a copy of it to have full editing capabilities.

   _Diagram 2: Customizing or viewing existing work queues_
   <img width="1493" alt="image" src="https://user-images.githubusercontent.com/101208896/162286576-4a95ca20-2bc6-41ba-bb53-b5837cb6996d.png">

   [> Next step (creating new work queues)](https://github.com/IBM/intelligence-suite/wiki/Extending-and-creating-custom-work-queues/#creating-work-queues)

## Creating work queues

To create a work queue, you must define the work queue, configure its criteria, preview the work queue, and then configure its resolution page.

#### To get started, click **New work queue** from the work queue library.

   _Diagram 3: Creating a new work queue_
   <img width="1498" alt="image" src="https://user-images.githubusercontent.com/101208896/162286680-0ec43730-0c42-4e73-b5ef-8e728b055e95.png">

   [> Next step (defining the queue)](https://github.com/IBM/intelligence-suite/wiki/Extending-and-creating-custom-work-queues/#defining-a-work-queue)

#### Defining a work queue:

* Enter a name for the work queue that will be visible to general users in your organization. You can edit this later.

   _Diagram 4:  Give your new work queue a name_
   <img width="1488" alt="image" src="https://user-images.githubusercontent.com/101208896/162286907-a6421dea-f3f1-4d67-972d-670ef279ce25.png">

* Review the logical name for reference. The logical name of the work queue uniquely identifies it in the system. This value is automatically generated based on the text that you enter in the name field, but you can change the logical name up until you save the work queue for the first time. The logical name must be a unique name. 

   _Diagram 5: Give your work queue a logical name_
   <img width="1493" alt="image" src="https://user-images.githubusercontent.com/101208896/162287082-1c26bca2-78c2-4fd0-8a1a-3f964a5d5592.png">

* Enter a description for the work queue to help your users understand the issue that it is addressing. This text displays next to the work queue name in the work queue list and starred queues list for your general users.

   _Diagram 6: Describe your work queue to your users_
   <img width="1496" alt="image" src="https://user-images.githubusercontent.com/101208896/162287138-92e0b92a-0945-45d0-85f2-946432b455ce.png">


* Set a priority level for the work queue based on how important the issue that it is addressing is to your organization. This number influences the sequence of the work queue list that is visible to general users. Work queues with the highest priority are listed first by default.

   _Diagram 7: Prioritize your work queue_
   <img width="1500" alt="image" src="https://user-images.githubusercontent.com/101208896/162287204-a0dbf77d-7235-4a59-8e1f-72366766bfe9.png">


* **Optional**: Activate the work queue by setting the toggle to **Active**. Activating a work queue makes it visible and available to others in your organization after you create it. Incomplete work queues are not visible to general users even if they are activated. Work queues must be both complete and activated to display for others. If you deactivate a work queue that is currently active, it will no longer be available for others to use.

   _Diagram 8: Activate your work queue_
   <img width="1500" alt="image" src="https://user-images.githubusercontent.com/101208896/162287265-8b51103a-d96b-452a-8859-174b89ff8b3a.png">

   [> Next step (configuring the criteria)](https://github.com/IBM/intelligence-suite/wiki/Extending-and-creating-custom-work-queues/#configuring-the-criteria)


#### Configuring the criteria:

1. Determine how the items in the work queue will be populated, either by:
  * Specifying criteria for IBM Intelligence Suite to process. Or,
  * Using an external source and uploading the items by [using an API](https://developer.ibm.com/apis/catalog/scintellsuite--supply-chain-intelligence-suite/api/API--scintellsuite--data-management/#addWorkItem).

      _Diagram 9: How do you want to populate items in the queue_
      <img width="1500" alt="image" src="https://user-images.githubusercontent.com/101208896/162287363-a7d7df44-cdc7-4427-98c6-f5987e3b169f.png">

2. Select the type of objects that will be worked on in this queue. For example, products, locations, or shipments.

   _Diagram 10: Select a primary data object type_
   <img width="1499" alt="image" src="https://user-images.githubusercontent.com/101208896/162287443-ab55eea3-c9a9-436e-b599-d5242cb59c2a.png">

3. Select a database view. Graph is the default view for each work queue, but you can pre-configure other optimized views based on your organization's needs.

   _Diagram 11: Select a database view (advanced)_
   <img width="1490" alt="image" src="https://user-images.githubusercontent.com/101208896/162287534-43b29fa0-2364-4f6b-b12b-7c47871df41a.png">

   _NOTE: database views are used when you find that the criteria you specified is complex and you find you want to optimize the corresponding query run by the Intelligence Suite when your users access your work queues lists of items.  This is an advanced topic and the default graph view will suffice for most situations.  Should you find the need to optimized the query, this setting can help you select a database view that is tailored to your needs._

4. If you chose to have IBM Supply Chain Intelligence Suite identify work items, specify criteria either by:

  * Using the **Criteria editor** tab, which is an easy to use tool that lets you build your criteria by entering conditions that are based on the fields available for each type of Business Object. Or,
  * Using the **Criteria source** tab, which is an advanced source view that lets you fine-tune and define your criteria by using operators and expressions that are not available to the criteria editor.

      _Diagram 12: Input your criteria_
      <img width="1501" alt="image" src="https://user-images.githubusercontent.com/101208896/162287616-20ac03ce-594a-49b6-acc1-617bbe1841d4.png">

[> Next step (previewing the queue)](https://github.com/IBM/intelligence-suite/wiki/Extending-and-creating-custom-work-queues/#previewing-the-work-queue)

#### Previewing the work queue:
Select the columns that will be visible in the work queue table and position them in the order that you want them to appear.

   _Diagram 13: Select columns for the table_
   <img width="1501" alt="image" src="https://user-images.githubusercontent.com/101208896/162287727-5aabf3db-a3fe-41f0-a310-c2d3809508cb.png">


   [> Next step (configuring the resolution page)](https://github.com/IBM/intelligence-suite/wiki/Extending-and-creating-custom-work-queues/#configuring-the-resolution-page)

#### Configuring the resolution page:

1. Select up to 50 resolutions for the work queue and determine the order that they will appear.

   _Diagram 14: Select resolution options_
   <img width="1500" alt="image" src="https://user-images.githubusercontent.com/101208896/162287869-6f10b675-169c-4711-a127-f7f15d540ec9.png">

   Once resolutions are selected they can also easily be reordered.

   <img width="1112" alt="image" src="https://user-images.githubusercontent.com/101208896/162330482-6adedef2-1aff-44a7-9fc5-a8af438da8c5.png">

   Drag the <img width="24" alt="image" src="https://user-images.githubusercontent.com/101208896/162330534-e9c10472-4461-470c-ab76-1b9e2a32485f.png"> icon to change the order.



2. Define the work item title by selecting which elements will compose the title of the work item on the resolution page. For example, a selection of product ID and location ID would result in a title of Resolutions for ProductID - LocationID.
  
   _Diagram 15: Define the work item title_
   <img width="1500" alt="image" src="https://user-images.githubusercontent.com/101208896/162287970-e3cc51c7-4621-48ba-a83a-b5c6ec049ced.png">


3. Finally, click **Save** to save the work queue.

   _Diagram 16: Save your queue_
   <img width="1500" alt="image" src="https://user-images.githubusercontent.com/101208896/162288022-66d0060f-c320-4c77-8b4b-37e47808fe53.png">

Your work queue is now ready to be activated.  Once activated you can go to the **Work Queues** section of the Intelligence Suite and test your work as a general user would use it.


## Related Topics
   - [Extending and creating custom resolutions](https://github.com/IBM/intelligence-suite/wiki/Extending-and-creating-custom-resolutions)

      Sample resolutions are provided as starting points for you to customize and build upon. You can also create your own custom resolutions. 

   - [Extending and creating custom actionable workflows](https://github.com/IBM/intelligence-suite/wiki/Extending-and-creating-custom-actionable-workflows)

     There are two types of resolutions: best practice recommendations and actionable workflows. Both resolution types contain information about each step that is required to complete a resolution, but actionable workflows allow you and other users in your organization to take action directly within the Intelligence Suite. Sample best practice resolutions are provided as starting points. You can extend and customize the samples or create new resolutions to address custom business needs. 

   - [Extending and creating a custom research assistant experience](https://github.com/IBM/intelligence-suite/wiki/Extending-and-creating-a-custom-research-assistant-experience)

      The Watson Research Assistant is a resource that can help you resolve work items in your work queues. You can build your own dialog skills and have the assistant support your skills, so that the assistant can answer questions or requests that are specific to your business needs.

#### Parent topic:  
  -  [Solution Guide](https://github.com/IBM/intelligence-suite/wiki/)

