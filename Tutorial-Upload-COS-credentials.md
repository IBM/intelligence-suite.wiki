## Tutorial Overview
As a developer of an application, you may need to send data you have to the Intelligence Suite for storage and/or processing needs. In [Tutorial Ingest 102](Tutorial-Ingest-102) you learned to insert and update objects within the Intelligence Suite. In [Tutorial-Query-101](Tutorial-Query-101) you learned to query those events within the Intelligence Suite.  In this exercise, you will learn how to setup common COS credentials for your tenant that you can later use for importing/exporting event data to/from a Cloud Object Store (COS) account of your choosing.

## What you will learn
At the end of this tutorial, you will have learned:
* How to upload COS credentials for your COS account that you can later use for import or export purposes.

## Pre-reqs
_(Some of these apis will likely have public apis at a later date)_
* Read through how to add [JWT-Authentication](https://github.com/IBM/intelligence-suite/wiki/APIc-Authentication-and-Authorization) to your http requests to the Intelligence Suite REST and Graph apis, and be sure pass this auth header in each API in this tutorial.  **NOTE:  If you fail to pass this auth header you will get a 401 from the Intelligence Suite APIs.**

## Steps
#### 1. Complete all pre-reqs logon to the P2PaaS Rex VPN.
#### 2. Create Service credentials for your COS bucket
* Login to your [IBM Cloud](https://cloud.ibm.com/) account.
* Open up the `Resource list`
* Expand the `Storage` section and select your desired COS resource group.
* Select `Service credentials` in left menu.
* Select `New credential` to create a new service credential.
* Name the credential and grant it the appropriate role. For use in batch import or export to the Intelligence Suite, please select Role: writer.
![create Service for get APIkey](images/Tutorials/createApikey.png) 
* Get the APIkey from your `Service credentials` details.
* Also make note of `resource_instance_id` from your `Service credentials` details, as you will likely need this later setting up an import or export rule.

#### 3. Upload your IBM Cloud Object Store (COS) APIkey credentials to the Intelligence Suite
![Upload APIkey](images/Tutorials/upload%20APIkey.png)

* Using an HTTP tool such as [Postman](https://learning.getpostman.com/docs/postman/launching_postman/installation_and_updates/) set the url to https://api.ibm.com/infohub/run/metadata/api/v1/na/tenants/{tenantId}/cos/{secretName}
* Set the method to `PUT`
* `Content-Type: application/json`
* example APIkey:
```json
{
    "value":"{{APIkey}}"
}
```
**Note: secretName must match the _regular expression_ `[a-zA-Z_][a-zA-Z0-9_]`***

#### 4. Make note of your `secretName` as you will likely need it when setting up and import or export rule.


## Related topics
 - [Onboarding your data](https://github.com/IBM/intelligence-suite/wiki/Onboarding-your-data)
   Load and manage your IBM Intelligence Suite data by understanding the data model and how to upload your own data into the system.

#### Parent topic:  
  -  [Solution Guide](https://github.com/IBM/intelligence-suite/wiki)

