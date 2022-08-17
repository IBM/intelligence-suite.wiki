A business rule allows implementors to extend the business logic to solve complex custom problems.  While some problems can be detected and analyzed with simple data queries or through the suite's extensive [business rules](https://github.com/IBM/intelligence-suite/wiki/Extending-and-creating-custom-business-rules),  the suite is also designed to allow externally computed business logic.  Export rules can easily be defined to send data from the suite into external systems of your choosing, allowing you to mix internal data processing with external compute seamlessly. 

Sample rules are provided as starting points. You can extend and customize the samples or create new export rules to pinpoint and address custom business needs. 


## Overview
There are three main approaches to exports:
* A one time export
* A repeated scheduled export
* A streaming export

You can also mix and match one time exports with streaming exports to allow you to first get an initial export and then keep that export up to date with changes as they stream in.

Exports can use the default json format or can optionally add a transform step to change the format to CSV.

## Tutorials
Below are various tutorials to help guide you in setting up export rules:

   - [Data Export 101](https://github.com/IBM/intelligence-suite-data-platform/wiki/Tutorial-Data-Export-101)

      Create a rule that exports a subset of your event data to an IBM Cloud Object Storage (COS) bucket of your choosing.

   - [Data Export 102](https://github.com/IBM/intelligence-suite-data-platform/wiki/Tutorial-Data-Export-102)

      Create a rule that exports a subset of historical object data to a COS bucket of your choosing.

   - [Data Export 103](https://github.com/IBM/intelligence-suite-data-platform/wiki/Tutorial-Data-Export-103)

      Create a rule that both exports a subset of historical object data as well as exports future data to a COS bucket of your choosing.

 - [Data Export 104](https://github.com/IBM/intelligence-suite-data-platform/wiki/Tutorial-Data-Export-104)

      Create a rule that transforms the data from json to CSV format during the export process.

## Related Topics

   - [Extending the suite](https://github.com/IBM/intelligence-suite/wiki#extending-the-intelligence-suite)


#### Parent topic:  
  -  [Solution guide](https://github.com/IBM/intelligence-suite/wiki/)