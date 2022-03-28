# Solution guide

## Our solutions are as unique as your problems

IBM Supply Chain Intelligence Suite combines the power of AI and the speed of automation to help you quickly gauge the status of your supply chain and take action when disruptions occur.

The cloud service ingests data from your supply chain and visualizes it in dashboards, widgets, and list views. The result is an aggregated, unified view of your supply chain that reveals patterns and trends across multiple siloed data sources.

_(For more information about how to use the Intelligence Suite as a general user, including how to [login](https://www.ibm.com/docs/en/SSS9AV2/topics/q_first_steps_login.html), please visit the [IBM Supply Chain Intelligence Suite overview](https://www.ibm.com/docs/en/scis?topic=overview))_

--------
## Solution guide overview
This guide is for application developers and administrators looking to explore, implement or learn about the following:
- [Adding users to your account](https://github.com/IBM/intelligence-suite/wiki/Solution-Guide%3A-Supply-Chain-Intelligence-Suite/#getting-started)
- [Loading data into the suite](https://github.com/IBM/intelligence-suite/wiki/Solution-Guide%3A-Supply-Chain-Intelligence-Suite/#onboarding-your-data-into-supply-chain-intelligence-suite)
- [Extending and customizing the suite to solve evolving client business needs](https://github.com/IBM/intelligence-suite/wiki/Solution-Guide%3A-Supply-Chain-Intelligence-Suite/#extending-supply-chain-intelligence-suite)
- [Exporting data from the suite](https://github.com/IBM/intelligence-suite/wiki/Solution-Guide%3A-Supply-Chain-Intelligence-Suite/#exporting-data-from-the-supply-chain-intelligence-suite-to-external-systems)
- [Exploring numerous sample solution extensions](https://github.com/IBM/intelligence-suite/wiki/Solution-Guide%3A-Supply-Chain-Intelligence-Suite/#exploring-sample-solutions-in-the-use-case-library)
- [Earning a badge certifying you as a Supply Chain Intelligence Suite application developer](https://github.com/IBM/intelligence-suite/wiki/Solution-Guide%3A-Supply-Chain-Intelligence-Suite/#training-material-and-reference-documentation)
- [Joining our community](https://github.com/IBM/intelligence-suite/wiki/Solution-Guide%3A-Supply-Chain-Intelligence-Suite/#getting-involved)

## Getting started
* [Adding users to your account and organizations](Account-and-organization-overview)
* [Getting access to the APIs](https://developer.ibm.com/apis/catalog/scintellsuite--supply-chain-intelligence-suite/Getting%20Started)

## Onboarding your data into Supply Chain Intelligence Suite
Bring data in from different siloed systems across your supply chain, into a centralized common framework
* #### [Onboarding your data](https://github.com/IBM/intelligence-suite/wiki/Onboarding-your-data:-Supply-Chain-Intelligence-Suite)

   Load and manage your IBM Supply Chain Intelligence Suite data by understanding the data model and how to upload your own data into the system.

     <details>
        <summary>view more ...</summary>

  - [Recommended: Loading data by using CSV files](https://github.com/IBM/intelligence-suite/wiki/Loading-data-by-using-CSV-files:-Supply-Chain-Intelligence-Suite)

     It is recommended that you use a flat file simple canonical CSV format for your data loads, so that your data is easy to build, consume, and initially load.


  - [Loading data by using JSON files](https://github.com/IBM/intelligence-suite/wiki/Loading-data-by-using-JSON-files:-Supply-Chain-Intelligence-Suite)

    As an alternative to using CSV files, you can load your data by using JSON files.

  - [Exploring the data model](https://github.com/IBM/intelligence-suite/wiki/Exploring-the-data-model:-Supply-Chain-Intelligence-Suite)

    The data model demonstrates the relationships between the data objects used by Supply Chain Intelligence Suite. The data that you load are used to populate the Control Tower dashboards and details pages.

  

  - [Extending the data model and creating custom attributes](https://github.com/IBM/intelligence-suite/wiki/Extending-the-data-model-and-creating-custom-attributes:-Supply-Chain-Intelligence-Suite)

    The business object data model can also be extended to support custom attributes specific to your organization's needs.

     </details>

## Extending Supply Chain Intelligence Suite
Identify new problems that you need to solve, automate actions and recommendations and gain insight into your data through advanced analytics and rule processing
* #### [Extending and creating custom dashboards](https://github.com/IBM/intelligence-suite-user-interface/wiki)

   Customize how and where data is displayed in IBM Supply Chain Intelligence Suite by managing dashboards and widgets. Dashboard and widget libraries can be leveraged in the platform and used on page layouts by calling REST APIs to suit your business needs.
* #### [Extending and creating custom work queues](https://github.com/IBM/intelligence-suite/wiki/Extending-and-creating-custom-work-queues:-Supply-Chain-Intelligence-Suite)

   Sample work queues, resolutions, **actionable workflows** and **Watson research assistant** skills are provided as starting points. You can extend and customize the samples or create new ones to pinpoint and address custom business needs. 

     <details>
        <summary>view more ...</summary>

   - [Extending and creating custom resolutions](https://github.com/IBM/intelligence-suite/wiki/Extending-and-creating-custom-resolutions:-Supply-Chain-Intelligence-Suite)
     
      Sample resolutions are provided as starting points for you to customize and build upon. You can also create your own custom resolutions. 

   - [Extending and creating custom actionable workflows](https://github.com/IBM/intelligence-suite/wiki/Extending-and-creating-custom-actionable-workflows:-Supply-Chain-Intelligence-Suite)
     
      Any resolution can also easily be converted to an actionable workflow using IBM Business Automation Workflow. Sample workflows are also available to help you get started. You can use these samples as is, or create your own custom workflows. 

    - [Extending and creating a custom research assistant experience](https://github.com/IBM/intelligence-suite/wiki/Extending-and-creating-a-custom-research-assistant-experience:-Supply-Chain-Intelligence-Suite)

      The Watson Research Assistant is a resource that can help you resolve work items in your work queues. You can build your own dialog skills and have the assistant support your skills, so that the assistant can answer questions or requests that are specific to your business needs.
 </details>

* #### [Extending the Supply Chain Assistant](https://github.com/IBM/intelligence-suite/wiki/Extending-the-supply-chain-assistant:-Supply-Chain-Intelligence-Suite)

   Build your own dialog skills and have the assistant support your skills, so that the Supply Chain Assistant can answer questions or requests that are specific to your business needs throughout the entire suite.


* #### [Extending the business logic with custom data processing rules](https://github.com/IBM/intelligence-suite/wiki/Extending-and-creating-custom-business-rules:-Supply-Chain-Intelligence-Suite)

   Sample rules are provided as starting points. You can extend and customize the samples or create new data processing rules to pinpoint and address custom business needs.

* #### [Extending the data model and creating custom attributes](https://github.com/IBM/intelligence-suite/wiki/Extending-the-data-model-and-creating-custom-attributes:-Supply-Chain-Intelligence-Suite)

    The business object data model can also be extended to support custom attributes specific to your organization's needs.




## Exporting data to external systems

* #### [Integrating your data with external systems](https://github.com/IBM/intelligence-suite/wiki/Integrating-your-data-with-external-systems:-Supply-Chain-Intelligence-Suite)
   
   Data within the suite can be easily exported to the [IBM Cloud](https://cloud.ibm.com/) with custom rules.  This data can then be easily integrated with external systems.

## Exploring sample solutions in the use-case library
Learn about the art of the possible by exploring sample solutions.  Explore numerous intelligence suite dashboard and a variety of work queues to solve a spectrum of problems.  Utilize example resolutions and automated workflow examples.  
* [Supply chain solutions](https://github.com/IBM/intelligence-suite-supply-chain-solutions/wiki)

## Training material and reference documentation
* [Supply Chain Intelligence Suite Training](https://learn.ibm.com/course/view.php?id=10560)
 
  Earn a badge by completing the training.

* [API documentation](APIHub)
* [API security documentation](API-Security)

## Getting involved
* Join the [IBM Supply Chain community - Supply Chain Intelligence Suite](https://community.ibm.com/community/user/supplychain/communities/community-home?CommunityKey=3bbd1e78-d1d0-4884-b4da-867a24f3bc81)
* Requests access or demos (external) - Send a request to scisteam@ibm.com