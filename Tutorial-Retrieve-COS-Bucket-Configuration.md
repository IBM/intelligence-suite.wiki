## Tutorial Overview
As a developer of an application, you may need to send data you have to the Intelligence Suite for storage and/or processing needs.  In this exercise, you will learn how to obtain the COS bucket configuration, include it's private endpoint and its region/location. You will need these values when creating COS-based import/export rules in the Intelligence Suite.

## What you will learn
At the end of this tutorial, you will have learned:
* How to obtain **private** endpoint and the region/location for your COS bucket that you can later when setting up import or export COS rules in the Intelligence Suite.

## Steps
#### 1. Login to you IBM Cloud account [here.](https://cloud.ibm.com/)
#### 2. Navigate to the bucket's configuration details.
* Open up the Resource list
* Expand the Storage section and select your desired COS resource group.
* Choose Buckets in left menu.
* Search for your bucket in the search filter.
![Search bucket](https://user-images.githubusercontent.com/101208896/168291637-277e110d-8779-4d89-bf6f-a73c3cdddf3d.png)* Click on the bucket name.
* Choosing `Configuration` in the left menu.
![Click configuration](https://user-images.githubusercontent.com/101208896/168291698-f9f19df8-d87b-4037-9bbe-42231e6c9b82.png)#### 3. Copy the endpoint marked as private.
![Bucket private endpoint](https://user-images.githubusercontent.com/101208896/168291756-af31e0dd-7367-4685-842c-5022800a69b3.png)#### 4. Copy the value next to `Location`


## Related topics
 - [Onboarding your data](https://github.com/IBM/intelligence-suite/wiki/Onboarding-your-data)
   Load and manage your IBM Intelligence Suite data by understanding the data model and how to upload your own data into the system.


#### Parent topics:  
  -  [Tutorial Data Import 101](https://github.com/IBM/intelligence-suite/wiki/Tutorial-Data-Import-101)

  -  [Solution Guide](https://github.com/IBM/intelligence-suite/wiki)