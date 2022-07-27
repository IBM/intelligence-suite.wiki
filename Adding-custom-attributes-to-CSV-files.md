
#### Custom Attributes support in CSV Data Import

SCIS supports creating custom attributes extending the business object definitions. This section describes how custom attributes can be ingested through CSV data files 

###Pre-requisites###

1. Custom attributes are defined on the business object using the standard metadata APIs.  See [Extending the data model and creating custom attributes](Extending-the-data-model-and-creating-custom-attributes).
2. Ensure you are familiar with [loading data by using CSV files](Loading-data-by-using-CSV-files)

Once the custom attributes are defined on the business object model, these attributes can now be imported through CSV data ingest. Let's assume, a new custom attribute is defined like below

```
{
    "tenantId": "<>",
    "name":"myAttribute01String",
    "scalarType": "STRING",
    "businessObjectType": "Order"
}

```
As per the above definition, a new attribute `myAttribute01String` is defined with dataType as `STRING` for the objectType `Order`.  The custom attribute can now be added to the CSV file header 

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
