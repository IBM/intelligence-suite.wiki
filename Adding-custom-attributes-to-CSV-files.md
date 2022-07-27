## Tutorial Overview
As a developer of an application, you may need to send data to InfoHub in batches from external data stores like IBM Cloud Object Store (COS). In this exercise, you will learn how to write a rule to programmatically import a CSV file from a Cloud Object Store bucket into your InfoHub tenant, and then query those events in InfoHub as you did in [Tutorial-Query-102](Tutorial-Query-102).  

## What you will learn
At the end of this tutorial, you will have learned:
* How to create an Import rule that looks for CSV data in COS files and imports the data to InfoHub as `BusinessObjectEvents`.
* Monitor the status of the import.
* Verify the data was imported from COS by running an Infohub GraphQL query.

## Pre-reqs
* Currently, you must be on the P2PaaS (Rex/Pulse) VPN to access some of the APIs listed below.  If you have not signed up for this VPN you can find instructions [here](P2PaaS-VPN-Setup). 
_(Some of these APIs will likely have public APIs at a later date)_
* Before you start, you should make sure you register the tenant in InfoHub following [Tutorial Tenant 101 Step 2](Tutorial-Tenant-101#2-register-a-new-tenant), then use the tenantId returned in this tutorial.
* Before you start, you should make sure you get and [Upload your COS credentials](Tutorial-Upload-COS-credentials).  Make note of your the `secretName` you used when uploading the `apikey` to your InfoHub tenant configuration, as you will need it below in your import rule. Also make note of your COS `instanceid`, as you will need this value below as well.
* Before you start, [retrieve the **private** endpoint and region for your COS bucket](Tutorial-Retrieve-COS-Bucket-Configuration). Also make note of your bucket's name.
* [Tutorial-Query-102](Tutorial-Query-102) for verifying the data imported.
* [Tutorial-Query-106](Tutorial-Query-106) for learning how to query for error events.
* Read through how to add [JWT-Authentication](JWT-Authentication) to your HTTP requests to InfoHub REST and Graph APIs, and be sure to pass this auth header in each API in this tutorial.  **NOTE:  If you fail to pass this auth header you will get a 401 from InfoHub APIs.**

## Steps
#### 1. Create a data Import Rule
* Using an HTTP tool such as [Postman](https://learning.getpostman.com/docs/postman/launching_postman/installation_and_updates/) set the url to ```https://metadata.infohub.shared-services-wdc.np.wce.ibm.com/api/v1/data/import/rules```
* Set the method to POST
* `Content-Type: application/json`
* Set the request's Body to the following content: 
```
{
  "name": "My first COS CSV bulk import rule",
  "tenantId": "{{YOUR TENANT ID HERE}}",
  "instructions": {
    "transform": {
      "schema": "USE_DEFAULT",
      "deleteTransformFileAfterRoutedToDestination": "true",
      "transformedFilePrefixName": "csvTransform",
      "sourceFormat": "csv"
    },
    "routeTo": {
      "streamingIngest": {
        "priority": "1"
      },
      "destinationType": "streamingIngest"
    },
    "source": {
      "sourceType": "COS",
      "COS": {
        "bucketName": "{{YOUR BUCKET NAME HERE}}",
        "prefixName": "{{YOUR PREFIX NAME HERE}}",
        "endpoint": "{{YOUR COS PRIVATE END POINT HERE}}",
        "instanceId": "{{YOUR COS INSTANCE ID HERE!}}",
        "bucketRegion": "{{YOUR COS BUCKET LOCATION HERE}}",
        "secretName": "{{YOUR SECRET NAME HERE}}",
        "isPublicUrl": "false"
      }
    }
  }
}
```

**NOTE**: Fill in the `secretName` below that you uploaded to InfoHub during the '[upload your COS credentials](Tutorial-Upload-COS-credentials)' prerequisite step. Also fill in an appropriate `endpoint`, `bucketName`, `instanceId` and `bucketRegion` for your COS bucket. You should have made note of this information during [this](Tutorial-Retrieve-COS-Bucket-Configuration) prerequisite step. Make sure to use the **private** endpoint for your COS bucket.  You can optionally include a `prefixName` which will be used to prefix any CSV files uploaded to your COS bucket. It is recommended to specify a prefix, and the prefix should be specific for import CSV processing and not be a prefix used for other purposes, like for data export (see [Tutorial Export 101](Tutorial-Data-Export-101)).
 
For the `transform` section:
* Use the `USE_DEFAULT` value for schema
* Set the flag `deleteTransformFileAfterRoutedToDestination` to false if the intermediate file generated needs to be retained after the completion of the transformation (default value is true so the intermediate files will be automatically deleted after the completion of each transformation)
* Set the `sourceFormat` value to `csv` (currently only csv is supported)
* Set the `transformedFilePrefixName` value for naming the intermediate file generated in your COS bucket as part of the transformation process from CSV to JSON. The default value is `csvTransform`.


_Note: If a **private** endpoint is not used, set the value of `"isPublicUrl":` to `"true"`_

Example

```
{
    "instructions": {
        "routeTo": {
            "streamingIngest": {
                "priority": "1"
            },
            "destinationType": "streamingIngest"
        },
        "transform": {
            "sourceFormat": "csv",
            "schema": "USE_DEFAULT",
            "transformedFilePrefixName": "aixchange-output",
            "deleteTransformFileAfterRoutedToDestination": "false"
        },
        "source": {
            "sourceType": "COS",
            "COS": {
                "bucketRegion": "us-east",
                "bucketName": "aihub-ih-prod-int-batch-ingest",
                "endpoint": "https://s3.private.us-east.cloud-object-storage.appdomain.cloud",
                "secretName": "IH_INT_TEST",
                "instanceId": "<your_instance_id>",
                "prefixName": "transform/input/"
            }
        }
    },
    "name": "2021-08-12 Integration Transform and Import Rule",
    "tenantId": "<your_tenant_id>"
}
```

#### 2: Wait for your rule to load
* Using an HTTP tool such as [Postman](https://learning.getpostman.com/docs/postman/launching_postman/installation_and_updates/) set the URL to ```https://metadata.infohub.shared-services-wdc.np.wce.ibm.com/api/v1/data/import/rules/{{YOUR RULE ID HERE}}/status```
* Set the method to GET
* The new rule's status will be returned to you as follows:
```
{
    "code": "loading",
    "details": "Version 1.0 of this rule is in the process of being loaded. It will not start processing until it is finished loading"
}
```
* After roughly 30 seconds issue the GET call again until the new rule's status returns the following:
```
{
    "code": "live",
    "details": "Version 1.0 of this rule is live and processing"
}
```

#### 3. Prepare a file with CSV complying to IH canonical model:
* The file must contain individual events in CSV format, with **each event on a new line.** 
* The name of the file may **not** contain any of these characters: `/\":'?<>&*|`
* All the events in each uploaded file are assigned a unique [batchId](https://github.ibm.com/SC-Shared-Services/planning/wiki/Tutorial-Data-Import-101#5-monitor-the-status-of-your-upload), which can be used to query the events or objects through the `batchTraceId` attribute in a simple filter as shown in the [query](https://github.ibm.com/SC-Shared-Services/planning/wiki/Tutorial-Data-Import-101#6-check-your-imported-data-).
* Below are some sample CSV entries. Place these in a file and edit the fields appropriately:

```
product.partNumber,location.locationIdentifier,startDate,duration,planParentType,planType,quantity,quantityUnits,planningCycle,source,sourceLink
FM400042111,Barrie_DC,LOW_DATE,1,PLAN,PRODUCT,100,EACH,2021Q4,,SET_NULL
FM400042111,Barrie_DC,LOW_DATE,1,PLAN,PRODUCT,100,EACH,2021Q4,,SET_NULL
FM400042111,Barrie_DC,LOW_DATE,1,PLAN,PRODUCT,100,EACH,2021Q4,,SET_NULL
FM400042111,Barrie_DC,LOW_DATE,1,PLAN,PRODUCT,100,EACH,2021Q4,,SET_NULL
FM400042111,Barrie_DC,LOW_DATE,1,PLAN,PRODUCT,100,EACH,2021Q4,,SET_NULL

```

* When any string field needs to set an empty string, please replace it with the sepcial character: SET_NULL, and it represents ""
* When any data field needs to set a default low data, please replace it with the special character: LOW_DATE, and it represents "1900-01-01T00:00:00.000".

For the purpose of this tutorial and example, the file is named `DemandPlanFGs-PLAN-csv01.csv`

**NOTE**: If you specified a `prefixName` in the import rule, **do not** add the prefix name to the name of the file that you will upload. The COS UI will escape the backslash and your import will not proceed as expected. Instead, there is a text box entry in which you can specify the prefix in the 'Upload' COS UI. Again, be sure the prefix value is unique for CSV import processing and does not coincide with a prefix used for other files, as the Import Rule will attempt to process invalid files for import.

#### 4. Upload the file to the COS bucket and prefixName you specified in your import rule in Step 1 above:
* Login your [IBM Cloud](https://cloud.ibm.com/) account. 
* Open up the `Resource list`
* Expand the `Storage` section and select your desired COS resource group.
* Choose <resource> in `Storage` in `Resource list`. 
* Choose `Buckets` in the left menu, and find your `BucketName`, which in this example was set to 'aihub-ih-prod-int-batch-ingest'.
* Click the `Upload` button.
* If you specified a prefixName in the rule, be sure to specify that prefix. There is a special text box labeled `Prefix for objects (optional)` in the COS `Upload` UI where you can enter your prefix. Be sure to end the prefix with a `/` at the end. **Do not** add the prefix name to name of the file that your will upload or the COS UI will escape the backslash and your import will not proceed as expected.
* The tag `objectType` needs to be added to the file. Steps to add `objectType` as a tag are as follows: 
  * Click `Advanced settings` to expose the **Tags** option.
  * Click **Add** to add a new tag to the file.
  * Specify the key name `objectType` and value `Product` to coincide with the example CSV content above.
* Finally click on `Upload` button to finally upload the file to your COS bucket.

**NOTE** The value for `objectType` tag is expected to be the objectType definition as configured on InfoHub. Example
* Inventory
* SupplyPlan
* DemandPlan
* Order
* OrderLine 

For a complete list of tags please refer to InfoHub documentation

Once the file is uploaded, and the tag `objectType` was set the file should be present in your COS bucket, within the specified prefix.

![DataImport-FileUpload](https://github.ibm.com/SC-Shared-Services/planning-DataScienceHub/blob/wiki-images/Images/Tutorial-Data-Import-102-InputFile.png)

You can verify that the tag `objectType` was set correctly for the file 

![DataImport-FileUploadTag](https://github.ibm.com/SC-Shared-Services/planning-DataScienceHub/blob/wiki-images/Images/Tutorial-Data-Import-102-InputFile-Tag.png)


#### 5. Monitor the status of your upload:

The uploaded CSV data goes through a series of steps 
* CSV is read and transformed to canonical definition 
* Transformed data is published to the `transformedFilePrefixName` defined in the import rule 
* Transformed data is ingested 

For each step, status can be monitored through a series of documents published to your COS bucket as a part of the entire process. The pertinent status files and their locations are as follows.

**NOTE**: It may take several minutes for the import service to see your new file on COS (0-10 mins). Periodically refresh the COS bucket view to see if any of the above status files have been created. 

#### Import Status 

The import status provides an overall status and summary of the entire data transform and ingests process. 
The status file will be uploaded into a file in your COS bucket by InfoHub for every batch of records uploaded. The progress file will be in the following format/location within your COS bucket:

`importStatus/streamingIngest/<yourPrefixName>/<yourUploadedObjectFileName>_<fileUploadTimestampHere>_status.json`

In this example, the data was routed to `streamingIngest` and read from prefix `transform/input/`, so the status file published to COS will be in the below path format

`importStatus/streamingIngest/transform/input/DemandPlanFGs-PLAN-csv01.csv_<fileUploadTimestampHere>_status.json`

![Tutorial-TransformStatus](https://github.ibm.com/SC-Shared-Services/planning-DataScienceHub/blob/wiki-images/Images/Tutorial-Data-Import-102-transformStatusSummary.png)

The published status file provides details about the CSV that was read, transformed into canonical, and finally ingested into InfoHub.

#### Sample payload of the import status:

```
{
   "totalNumberOfRecords":35910,
   "bucketName":"aihub-ih-prod-int-batch-ingest",
   "importStartTimestamp":"2021-11-12T15:01:36.998Z",
   "importCompletedTimestamp":"2021-11-12T15:02:11.139Z",
   "transformStartTimestamp":"2021-11-12T14:57:31.267Z",
   "transformEndTimestamp":"2021-11-12T15:00:33.000Z",
   "numberOfRowsImported":35910,
   "numberOfRowsRejected":0,
   "totalSizeBytes":2481357,
   "consumedBytes":20465220,
   "tenantId":"012b2b3c-044b-4bee-97bb-9a892ba90a4d",
   "objectName":"transform/input/DemandPlanFGs-PLAN-csv01.csv",
   "endTimestamp":"2021-11-12T15:02:11.139Z",
   "startTimestamp":"2021-11-12T14:57:31.267Z",
   "status":"COMPLETED"
}

```
 

#### Transform and Publish Summary

With the overall importStatus, the CSV ingest process also creates multiple sub-objects to provide additional details about each step. 

There are two summary files creates 
* Transform Summary
* Publish Summary

Both these status files are created in your COS for every batch of records transformed and ingested

```
importStatus/streamingIngest/<yourPrefixName>/transformStatus/<yourUploadedObjectFileName>_<fileUploadTimestampHere>_summary.json
importStatus/streamingIngest/<yourPrefixName>/transformStatus/<yourUploadedObjectFileName>_<fileUploadTimestampHere>_publish_summary.json

```

![Tutorial-TransformAndPublish](https://github.ibm.com/SC-Shared-Services/planning-DataScienceHub/blob/wiki-images/Images/Tutorial-Data-Import-102-transformSummaryandPublishDetails.png)


#####  Transform Summary

 This summary document provides visibility into valid records and also information about rows that are considered invalid for transforming from the CSV format to the InfoHub JSON canonical form. It can be found along the path 

`
importStatus/streamingIngest/<yourPrefixName>/transformStatus/<yourUploadedObjectFileName>_<fileUploadTimestampHere>_summary.json
`

**Sample Payload**

```
{
  "objectType" : "DemandPlan",
  "bucketName" : "aihub-ih-prod-int-batch-ingest",
  "objectName" : "transform/input/DemandPlanFGs-PLAN-csv01.csv",
  "startTimeStamp" : "2021-11-12T14:58:11.092Z",
  "endTimeStamp" : "2021-11-12T14:58:16.374Z",
  "numberOfInputRows" : 35910,
  "numberOfOutputRows" : 35910,
  "numberOfValidInputRows" : 35910,
  "numberOfInvalidInputRows" : 0,
  "rejectReasons" : [ ],
  "invalidInputRows" : "",
  "inputFileNameList" : [ "s3://aihub-ih-prod-int-batch-ingest/transform/input/DemandPlanFGs-PLAN-csv01.csv" ],
  "outputFileNameList" : [ "s3://aihub-ih-prod-int-batch-ingest/exchange/output/scis-batch-ingest-957af1ae-7509-4c9d-84ff-7c9600351676-pts9k/DemandPlanFGs-PLAN-csv01-csv-0001-pts9k.json", "s3://aihub-ih-prod-int-batch-ingest/exchange/output/scis-batch-ingest-957af1ae-7509-4c9d-84ff-7c9600351676-pts9k/DemandPlanFGs-PLAN-csv01-csv-0002-pts9k.json", "s3://aihub-ih-prod-int-batch-ingest/exchange/output/scis-batch-ingest-957af1ae-7509-4c9d-84ff-7c9600351676-pts9k/DemandPlanFGs-PLAN-csv01-csv-0003-pts9k.json", "s3://aihub-ih-prod-int-batch-ingest/exchange/output/scis-batch-ingest-957af1ae-7509-4c9d-84ff-7c9600351676-pts9k/DemandPlanFGs-PLAN-csv01-csv-0004-pts9k.json" ],
  "summaryFileName" : "importStatus/streamingIngest/transform/input/transformStatus/DemandPlanFGs-PLAN-csv01-csv_2021-11-12T14:57:47.746094Z_summary.json"
}

```
The transform summary provides further details about what object was read, how many rows were in the input CSV, valid or invalid row count, with some detail about invalid rows, and finally, the paths for the intermediate files created. All this information can be used for diagnosing issues in the overall import process. 

##### Publish Summary

This summary document provides visibility into the number of records and the file size that was published for final import, giving further visibility into the overall outcome of the transform and publish operation. 
 
The published summary file is available in your COS and will have the following format

`
importStatus/streamingIngest/<yourPrefixName>/transformStatus/<yourUploadedObjectFileName>_<fileUploadTimestampHere>_publish_summary.json
`

**Sample Payload**

```
{
  "startTimeStamp" : "2021-11-12T14:59:50.210Z",
  "endTimeStamp" : "2021-11-12T14:59:52.763Z",
  "numberOfAggregatedObjects" : 24,
  "numberOfInputObjects" : 200,
  "numberOfOutputObjects" : 176,
  "objectSize" : 24497460,
  "objectNo" : 4,
  "summaryFileName" : "s3://aihub-ih-prod-int-batch-ingest/importStatus/streamingIngest/transform/input/transformStatus/DemandPlanFGs-PLAN-csv01-csv_2021-11-12T14:57:47.746094Z_publish_summary.json",
  "inputFileNameList" : [ "s3://aihub-ih-prod-int-batch-ingest/exchange/output/scis-batch-ingest-957af1ae-7509-4c9d-84ff-7c9600351676-pts9k/DemandPlanFGs-PLAN-csv01-csv-0001-pts9k.json", "s3://aihub-ih-prod-int-batch-ingest/exchange/output/scis-batch-ingest-957af1ae-7509-4c9d-84ff-7c9600351676-pts9k/DemandPlanFGs-PLAN-csv01-csv-0002-pts9k.json", "s3://aihub-ih-prod-int-batch-ingest/exchange/output/scis-batch-ingest-957af1ae-7509-4c9d-84ff-7c9600351676-pts9k/DemandPlanFGs-PLAN-csv01-csv-0003-pts9k.json", "s3://aihub-ih-prod-int-batch-ingest/exchange/output/scis-batch-ingest-957af1ae-7509-4c9d-84ff-7c9600351676-pts9k/DemandPlanFGs-PLAN-csv01-csv-0004-pts9k.json" ],
  "outputFileNameList" : [ "s3://aihub-ih-prod-int-batch-ingest/aixchange-output/streamingIngest/transform/input//DemandPlanFGs-PLAN-csv01-csv-0001-pts9k.json", "s3://aihub-ih-prod-int-batch-ingest/aixchange-output/streamingIngest/transform/input//DemandPlanFGs-PLAN-csv01-csv-0002-pts9k.json", "s3://aihub-ih-prod-int-batch-ingest/aixchange-output/streamingIngest/transform/input//DemandPlanFGs-PLAN-csv01-csv-0003-pts9k.json", "s3://aihub-ih-prod-int-batch-ingest/aixchange-output/streamingIngest/transform/input//DemandPlanFGs-PLAN-csv01-csv-0004-pts9k.json" ]
}

```


#### 6. Check your Output data :

Once the import rule has finished running successfully, there are canonical JSON files created in the defined output prefix `transformedFilePrefixName`

 The path for the output JSON is below format

`<transformedFilePrefixName>/streamingIngest/<yourPrefixName>/<yourUploadedObjectFileName>_<sequence-uniqueId>.json`

![Tutorial-Import-Output](https://github.ibm.com/SC-Shared-Services/planning-DataScienceHub/blob/wiki-images/Images/Tutorial-Data-Import-102-TransformOutputCanonicalJsonFiles.png)

For one input CSV, there can be multiple output JSON created. The system creates each file with maximum of 10,000 rows.
When there are more than 10,000 records uploaded as a CSV, it is expected that there will be multiple output JSON files, each containing a max of 10,000 records
 


#### 8. Error - Import and Transform

In some instances, the input CSV uploaded may have either incorrect column values or incorrect order of the columns. When the import and transform are unable to process even a single row in SV, the entire file is not transformed. If that happens, the system creates multiple error summary and detail files providing valuable information into the reason for transform failure. 

As an example, for the purpose of this tutorial, we uploaded an invalid file for certain columns

```
product.partNumber,location.locationIdentifier,startDate,duration,planParentType,planType,quantity,quantityUnits,planningCycle,source,sourceLink
FM400042111,Barrie_DC,2021-10-26T12:00:00,1,PLAN,PRODUCT,INCORRECT-100,EACH,2021Q4,,
FM400042111,Barrie_DC,2021-10-27T14:00:05,1,PLAN,PRODUCT,100,EACH,2021Q4,,
FM400042111,Barrie_DC,2021-10-28,1,PLAN,PRODUCT,100,EACH,2021Q4,,
FM400042111,Barrie_DC,2021-10-29,1,PLAN,PRODUCT,100,EACH,2021Q4,,
FM400042111,Barrie_DC,2021-10-30,1,PLAN,PRODUCT,100,EACH,2021Q4,,
FM400042111,Barrie_DC,2021-10-31,1,PLAN,PRODUCT,100,EACH,2021Q4,,

```

When the ab love file is created and uploaded as per earlier defined steps, the transform results in a failure for the CSV ( as expected). 

The first step in the failure analysis is going through the importStatus file created. An example of the import status file, when a failure occurs is below

```
{
  "objectType" : "DemandPlan",
  "bucketName" : "aihub-ih-prod-int-batch-ingest",
  "objectName" : "transform/input/DemandPlanFGs-PLAN-Incorrect-csv02.csv",
  "startTimeStamp" : "2021-11-16T19:23:14.176Z",
  "endTimeStamp" : "2021-11-16T19:23:19.500Z",
  "numberOfInputRows" : 35910,
  "numberOfOutputRows" : 35908,
  "numberOfValidInputRows" : 35908,
  "numberOfInvalidInputRows" : 2,
  "rejectReasons" : [ "Line: FM400042111,Barrie_DC,2021-10-26T12:00:00,1,PLAN,PRODUCT,INCORRECT-100,EACH,2021Q4,, rejected. Reason: Parse error at column 3" ],
  "invalidInputRows" : "s3://aihub-ih-prod-int-batch-ingest/importStatus/streamingIngest/transform/input/transformStatus/DemandPlanFGs-PLAN-Incorrect-csv02-csv_2021-11-16T19:22:50.935041Z_error.txt",
  "inputFileNameList" : [ "s3://aihub-ih-prod-int-batch-ingest/transform/input/DemandPlanFGs-PLAN-Incorrect-csv02.csv" ],
  "outputFileNameList" : [ "s3://aihub-ih-prod-int-batch-ingest/exchange/output/scis-batch-ingest-1d15a64f-92a4-4304-bb98-84028e585fd4-xvvkh/DemandPlanFGs-PLAN-Incorrect-csv02-csv-0001-xvvkh.json", "s3://aihub-ih-prod-int-batch-ingest/exchange/output/scis-batch-ingest-1d15a64f-92a4-4304-bb98-84028e585fd4-xvvkh/DemandPlanFGs-PLAN-Incorrect-csv02-csv-0002-xvvkh.json", "s3://aihub-ih-prod-int-batch-ingest/exchange/output/scis-batch-ingest-1d15a64f-92a4-4304-bb98-84028e585fd4-xvvkh/DemandPlanFGs-PLAN-Incorrect-csv02-csv-0003-xvvkh.json", "s3://aihub-ih-prod-int-batch-ingest/exchange/output/scis-batch-ingest-1d15a64f-92a4-4304-bb98-84028e585fd4-xvvkh/DemandPlanFGs-PLAN-Incorrect-csv02-csv-0004-xvvkh.json" ],
  "summaryFileName" : "importStatus/streamingIngest/transform/input/transformStatus/DemandPlanFGs-PLAN-Incorrect-csv02-csv_2021-11-16T19:22:50.935041Z_summary.json"
}
```

The `numberOfInvalidInputRows` provides how many rows were invalid and `rejectReasons` provides a summary of reject reason for quick visibility into the error. 

To diagnose further into the error details, an additional detail file is created providing details about the error for each CSV row that was invalid.  

The error detail file is created in the below path

`importStatus/streamingIngest/<yourPrefixName>/transformStatus/<yourUploadedObjectFileName>_<fileUploadTimestampHere>_error.txt`

A sample of what the error file contains is below


```
Line: FM400042111,Barrie_DC,2021-10-26T12:00:00,1,PLAN,PRODUCT,INCORRECT-100,EACH,2021Q4,, rejected. Reason: Parse error at column 3
Line: FM400042111,Barrie_DC,2021-10-27T14:00:05,1,PLAN,PRODUCT,100,EACH,2021Q4,, rejected. Reason: Parse error at column 3

```

This provides clear details into the invalid column in the CSV. 

[DataImport-TransformError](https://github.ibm.com/SC-Shared-Services/planning-DataScienceHub/blob/wiki-images/Images/Tutorial-Data-Import-102-TransformStatusError.png)


#### 7. Check your imported data :
* Follow the [Tutorial-Query-102](Tutorial-Query-102) to query the object events uploaded to InfoHub. You can also grab the batch id from the Import Status file and run a simple filter query where `batchTraceId` matches the batch id assigned to your import.
* Example: Query number of object events with a particular 'batchTraceId':
```
{
  businessObjectEvents(
    simpleFilter: {
      batchTraceId: "BATCH ID FROM STATUS FILE",
      tenantId: "YOUR TENANT ID"
    }
  ) {
    totalCount
  }
}
```

* If you see any errors posted in your status file, or your query doesn't return all your expected data, try [querying for error events](Tutorial-Query-106) of types `IngestionErrorEventDetails` and `ProcessingErrorEventDetails` and look for possible format issues with your imported data.

#### 9. Optionally, update your Import rule
* Using an HTTP tool such as [Postman](https://learning.getpostman.com/docs/postman/launching_postman/installation_and_updates/) set the url to ```https://metadata.infohub.shared-services-wdc.np.wce.ibm.com/api/v1/data/import/rules/{{YOUR RULE ID HERE}}```
* Set the method to PUT
* Set the Body with the new rule
* You can optionally verify the rule was updated by changing the method to GET, and verifying that the return value shows the updated version of your rule.

#### 10. Optionally, delete your Import rule
* Using an HTTP tool such as [Postman](https://learning.getpostman.com/docs/postman/launching_postman/installation_and_updates/) set the URL to ```https://metadata.infohub.shared-services-wdc.np.wce.ibm.com/api/v1/data/import/rules/{{YOUR RULE ID HERE}}```
* Set the method to DELETE
* You can optionally verify that the rule was deleted by changing the http method to GET, which should return the following error message:
  `{"message":"rule {{YOUR RULE ID HERE}} does not exist"}`

#### 11. Optional - Reset the attribute values

Sometimes data is uploaded, and dates or String values need to be reset on the canonical objects. The transform supports the following rules to reset the attribute values on InfoHub

- when any string field needs to set an empty string, please replace it with the special character: `SET_NULL`, and it represents "".
- when any data field needs to set a default low data, please replace it with the special character: LOW_DATE, and it represents "1900-01-01T00:00:00.000".

ex: set the sourceLink to empty and reset the startDate 

```csv
product.partNumber,location.locationIdentifier,startDate,duration,planParentType,planType,quantity,quantityUnits,planningCycle,source,sourceLink
FM400042111,Barrie_DC,1900-01-01T00:00:00.000,1,PLAN,PRODUCT,100,EACH,2021Q4,,SET_NULL
FM400042111,Barrie_DC,1900-01-01T00:00:00.000,1,PLAN,PRODUCT,100,EACH,2021Q4,,SET_NULL
FM400042111,Barrie_DC,1900-01-01T00:00:00.000,1,PLAN,PRODUCT,100,EACH,2021Q4,,SET_NULL
FM400042111,Barrie_DC,1900-01-01T00:00:00.000,1,PLAN,PRODUCT,100,EACH,2021Q4,,SET_NULL
FM400042111,Barrie_DC,1900-01-01T00:00:00.000,1,PLAN,PRODUCT,100,EACH,2021Q4,,SET_NULL
```


#### 10. Optional - Customer Attributes support in CSV Data Import

SCIS (InfoHub) supports creating custom attributes extending the business object definitions. This section describes how custom attributes can be ingested through CSV data files 

**Pre-requisites** - Custom attributes are defined don the business object using the standard metadata APIs https://github.ibm.com/SC-Shared-Services/planning/wiki/Tutorial-Custom-Attributes-101

Once the custom attributes are defined on the business object model, these attributes can now be imported through CSV data ingest. Let's assume, a new custom attribute is defined like below

```
{
    "tenantId": "<>",
    "name":"myAttribute01String",
    "scalarType": "STRING",
    "businessObjectType": "Order"
}

```
As per the above definition, a new attribute `myAttribute01String` is defined with dataType as `STRING` for the objectType `Order`. _A sample CSV files for the Order object can be downloaded from https://github.com/IBM/intelligence-suite/wiki/Loading-data-by-using-CSV-files_

The custom attribute can now be added to the CSV file header 

```
orderIdentifier,orderType,vendor.organizationIdentifier,buyer.organizationIdentifier,shipFromInstructionLocation.locationIdentifier,shipToLocation.locationIdentifier,orderStatus,createdDate,requestedShipDate,requestedDeliveryDate,plannedShipDate,plannedDeliveryDate,quantity,quantityUnits,totalValue,orderValueCurrency,lineCount,totalShippedQuantity,exclude,sourceLink,extension.myAttribute01String
1000567251,INBOUND,SilverOptics,LightTree,SilverOptics - Dover,LT-1,Placed,2021-07-15T00:00:00,2021-07-22T00:00:00,2021-07-26T00:00:00,,,44,EA,4752.00,USD,1,,,http://lighttree.com/1000567251,myAttribute01Value1
1000567264,INBOUND,Ripley,LightTree,Ripley - Trenton,LT-1,Placed,2021-07-15T00:00:00,2021-07-22T00:00:00,2021-07-26T00:00:00,,,44,EA,15400.00,USD,1,,,http://lighttree.com/1000567264,myAttribute01Value2

```

In the above example, we have added the custom attribute, prefixed with the keyword `extension.` The value of the attribute is also defined in the right column order for each row ( in our example `myAttribute01Value1` and `myAttribute01Value2`)

The next step requires that the CSV schema definitions be associated with the corresponding CSV. Before uploading the data CSV to your IBM COS account, the schema file also needs to be uploaded. 

Download the default schema definitions to ensure that you are able to add the custom attributes to the schema 

 https://github.ibm.com/SC-Shared-Services/dshub-lib-datatype-transformers/tree/main/src/main/resources/events/metadata

In this example of Order, the schema will change to add the custom attribute in the specified order

```
<?xml version="1.0" encoding="UTF-8" ?>
<metadata>
    <attributes
        charset="UTF-8"
        delimiter=","
        header="true"
        locale="en_US"
        quote="&quot;"
        timezone="UTC"
        type="text"
        />
    <columns>
        <column name="orderIdentifier" type="String"/>
        <column name="orderType" type="String"/>
        <column name="vendor" type="String"/>
        <column name="buyer" type="String"/>
        <column name="shipFromInstructionLocation" type="String"/>
        <column name="shipToLocation" type="String"/>
        <column name="orderStatus" type="String"/>
        <column format="yyyy-MM-dd&apos;T&apos;HH:mm:ss" name="createdDate" type="datetime"/>
        <column format="yyyy-MM-dd&apos;T&apos;HH:mm:ss" name="requestedShipDate" type="datetime"/>
        <column format="yyyy-MM-dd&apos;T&apos;HH:mm:ss" name="requestedDeliveryDate" type="datetime"/>
        <column format="yyyy-MM-dd&apos;T&apos;HH:mm:ss" name="plannedShipDate" type="datetime"/>
        <column format="yyyy-MM-dd&apos;T&apos;HH:mm:ss" name="plannedDeliveryDate" type="datetime"/>
        <column name="quantity" type="long"/>
        <column name="quantityUnits" type="String"/>
        <column name="totalValue" type="double"/>
        <column name="orderValueCurrency" type="String"/>
        <column name="lineCount" type="long"/>
        <column name="totalShippedQuantity" type="double"/>
        <column name="exclude" type="String"/>
        <column name="sourceLink" type="String"/>
        <column name="extension.myAttribute01String" type="String"/>
    </columns>
</metadata>


```

The custom columns should be defined with the prefix `extension_ `. Any header attribute prefixed with `extension_` is assumed to be a custom attribute on the standard business object model. The supported data types for the custom attributes
- String
- long
- double
- date
- datetime

The next step is to ensure that the schema file is uploaded to COS. Please take a note of the prefix where the schema file is uploaded. Once the schema file is defined and uploaded, follow the standard procedure of creating a data import rule can ( as defined in the tutorial above) but this time specifying the schema in the rule definition. In our example, we uploaded the schema to `transform/schema` and associated the path in the data import rule.

NOTE: Similar to the data CSV's, associate objectType tag to the schema file as well. In this example, associate the tag on the schema file `objectType=Order`

```
{
    "instructions": {
        "routeTo": {
            "streamingIngest": {
                "priority": "1"
            },
            "destinationType": "streamingIngest"
        },
        "transform": {
            "sourceFormat": "csv",
            "schema": "transform/schema",
            "transformedFilePrefixName": "aixchange-output",
            "deleteTransformFileAfterRoutedToDestination": "false"
        },
        "source": {
            "sourceType": "COS",
            "COS": {
                "bucketRegion": "us-east",
                "bucketName": "aihub-ih-prod-int-batch-ingest",
                "endpoint": "https://s3.private.us-east.cloud-object-storage.appdomain.cloud",
                "secretName": "IH_INT_TEST",
                "instanceId": "<your_instance_id>",
                "prefixName": "transform/input/"
            }
        }
    },
    "name": "2021-08-12 Integration Transform and Import Rule",
    "tenantId": "<your_tenant_id>"
}
```

Once the rule is defined, you can now start uploading the data files as defined in the tutorial above. The transform and ingest services will pick the above data file ( with custom attributes) and transform to the InfoHub business object model, with custom attributes present in the transformed payload. 

To troubleshoot and triage the data transform and digest, you can continue with the regular steps as defined in the tutorial above.  
