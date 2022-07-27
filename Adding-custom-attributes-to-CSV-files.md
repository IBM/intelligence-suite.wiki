
#### Custom Attributes support in CSV Data Import

SCIS supports creating custom attributes extending the business object definitions. This section describes how custom attributes can be ingested through CSV data files 

### Prerequisites

Ensure you are familiar with [loading data by using CSV files](Loading-data-by-using-CSV-files)

### Step 1 - Define custom attributes in your tenant

Custom attributes are defined on the business object using the standard metadata APIs.  See [Extending the data model and creating custom attributes](Extending-the-data-model-and-creating-custom-attributes).

Example:
```
{
    "tenantId": "<>",
    "name":"myAttribute01String",
    "scalarType": "STRING",
    "businessObjectType": "Order"
}
```

### Step 2 - Create a custom schema file and load to COS

1. Download the default schema definitions for your business objects(s)
https://github.ibm.com/SC-Shared-Services/dshub-lib-datatype-transformers/tree/main/src/main/resources/events/metadata

2. Modify the schema files.  Add attributes to the schema list using this convention:
```
<column name="extension.myAttribute01String" type="String"/>
```

The completed schema file should look like this Order example:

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

3. Load the updated schema files into a COS folder/prefix

Take note of the folder/prefix, you will need it in the next step.  For example:

```
mySchemaFolder/My_Custom_Order_Schema.metadata
mySchemaFolder/My_Custom_Shipment_Schema.metadata
```

4. Add the associated `objectType` label to each schema file.  Similar to the required `objectType` on each uploaded CSV, each schema file must have a matching label so the correct schema is used for each loaded CSV.  If no custom schema file is present, the default schema is used.

Example:  `objectType` = `Order`

### Step 3 - Create or modify the import rule with the new schema

Modify the import rule using the instructions in [loading data by using CSV files](Loading-data-by-using-CSV-files) by changing the `schema` from `USE_DEFAULT` to the prefix path containing the schema files.  From the example above, the schema prefix is **mySchemaFolder**

```
"transform": {
  "schema": "mySchemaFolder",
  "deleteTransformFileAfterRoutedToDestination": "true",
  "transformedFilePrefixName": "csvTransform",
  "sourceFormat": "csv"
}
```

### Step 4 - Prepare the CSV file with custom attributes

Custom attribute columns can be added to your CSV using the prefix `extension_ ` in the header. Any header attribute prefixed with `extension_` is assumed to be a custom attribute on the standard business object model. The rest of the label after `extension_` is ignored.

From the example above, the new attribute `myAttribute01String` can be added to the CSV file header as shown below

```
orderIdentifier,orderType,vendor.organizationIdentifier,buyer.organizationIdentifier,shipFromInstructionLocation.locationIdentifier,shipToLocation.locationIdentifier,orderStatus,createdDate,requestedShipDate,requestedDeliveryDate,plannedShipDate,plannedDeliveryDate,quantity,quantityUnits,totalValue,orderValueCurrency,lineCount,totalShippedQuantity,exclude,sourceLink,extension.myAttribute01String
1000567251,INBOUND,SilverOptics,LightTree,SilverOptics - Dover,LT-1,Placed,2021-07-15T00:00:00,2021-07-22T00:00:00,2021-07-26T00:00:00,,,44,EA,4752.00,USD,1,,,http://lighttree.com/1000567251,myAttribute01Value1
1000567264,INBOUND,Ripley,LightTree,Ripley - Trenton,LT-1,Placed,2021-07-15T00:00:00,2021-07-22T00:00:00,2021-07-26T00:00:00,,,44,EA,15400.00,USD,1,,,http://lighttree.com/1000567264,myAttribute01Value2
```

### Step 5 - Load files to COS

Once the rule is defined, you can now start uploading the data files as defined in the tutorial above. The transform and ingest services will pick the above data file (with custom attributes) and transform to the business object model, with custom attributes present in the transformed payload. 
