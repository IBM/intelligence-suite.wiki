## NOTICE for all SCIS adopters using APIs

### What changed?

- BASIC authentication is no longer supported for federated IBMIDs to fetch a JWT using https://api.ibm.com/saascore/run/authentication-retrieve

### What is the impact?
- Any user with a federated IBMID **(this includes ALL IBM w3 IDs)** will get a 401 error when trying to retrieve a JWT token from this endpoint using BASIC authentication
- This is the JWT required for all subsequent data or UI API calls used when developing solutions in SCIS

### What happened and when?
- IBMID LDAP services was migrated to IBM cloud around June 23. The new LDAP service deprecated basic auth support for federated IDs.

### What do I need to do?
- All internal IBM users of SCIS APIs must change to IAM authentication in your scripts, postman collections, etc.

### How do I do this?
- See details below.  Summary:
  - Create a one-time IAM API key at https://cloud.ibm.com/login and store it
  - Modify your scripts.  Previously you needed only one call to get an Org specific JWT, now you will need two steps
    - Add a global API call to your script or postman to retrieve a short-lived IAM token based on your API key
    - Change all calls to https://api.ibm.com/saascore/run/authentication-retrieve from BASIC auth to Bearer token using the IAM token
  - No other changes are needed.  All subsequent API calls will use the saascore JWT as before

## Step 1 - PREREQUISITE - ONE TIME ONLY
- Create a long-lived IAM API key
  - Log in to https://cloud.ibm.com/login
  - Select "Manage" (top) -> "Access(IAM)" -> "API Keys" (left nav) -> "Create an IBM Cloud API Key"
  - This API key does not expire. Store it locally and keep it safe.

## Step 2 - MODIFY YOUR SCRIPTS AND COLLECTIONS
- Create a short-lived IAM token
```
curl --location --request POST 'https://iam.cloud.ibm.com/identity/token' \
--data-urlencode 'grant_type=urn:ibm:params:oauth:grant-type:apikey' \
--data-urlencode 'apikey=<<YOUR_IAM_APIKEY>>'
```

- Modify authentication on saascore JWT calls to use this token instead of BASIC auth
```
curl --location --request GET 'https://api.ibm.com/saascore/bluerun/authentication-retrieve?orgId=<<YOUR_ORGID>>\
--header 'X-IBM-Client-Id: saascore-<<YOUR_TENANTID>>' \
--header 'Authorization: Bearer <<YOUR_IAM_TOKEN>>'
```

## Tips and tricks

- Using Postman, `data-urlencode` is generated using type `x-www-form-urlencode` in the body message:
![image](https://user-images.githubusercontent.com/91155826/176490240-07c4d55f-00b5-4b14-8f9e-4dc366afdebd.png)

- Using Postman, you can automate passing the IAM token to your subsequent saascore JWT by creating a simple javascript snippet in `Tests` to define a global variable:
```
var response = pm.response.json();
pm.globals.set("iamJWT", response.access_token); 
```

- This global variable can be used in all subsequent saascore JWTs automatically:
![image](https://user-images.githubusercontent.com/91155826/176490709-770b1f67-d74e-41b4-b01f-d215755ef0d4.png)

- Similarly, the saascore JWT can be created as a collection variable by defining a script in `Tests`:
```
var response = responseBody;
pm.collectionVariables.set("saascoreJWT", response); 
```

- Then pass the value to all API calls in your collection using this variable
![image](https://user-images.githubusercontent.com/91155826/176491087-f7cd475d-6856-432b-a3e9-0c3d88e5a2a1.png)
