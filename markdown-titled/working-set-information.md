# Working-Set Information

_Source HTML: dg_swagger_workingset_information.html_

Working-Set Information

Since Codebeamer release 2.0, a new endpoint is available in Swagger to get information on working-sets based on working-set ID:

``` Preformatted
GET/v3/working-sets/{workingSetId}
```

The parent-child hierarchy is returned as well in the response.

Usage

To get information on a working-set based on working-set ID,

1. Use the GET/v3/working-sets/{workingSetId} endpoint in Swagger.

2. Add the working-set ID to the workingSetId field.

3. The usage of the includeDeleted field is optional.

â—¦ If set to -- or to false, working-sets deleted from the project are not listed in the response .

â—¦ If set to true, even the deleted working-sets, if any, are displayed in the response.

4. Click Execute.

![](../../codebeamer/images/workingSetId.png)

In the Server response section, Code 200 is displayed, that is, the API call has been executed successfully.

The Response body contains the following information about the listed working-sets:

[TABLE]

Was this helpful?
