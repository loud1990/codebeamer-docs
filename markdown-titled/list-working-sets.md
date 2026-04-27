# List Working-Sets

_Source HTML: dg_swagger_list_workingsets.html_

List Working-Sets

Since Codebeamer release 2.0, a new endpoint is available in Swagger to list information on working-sets based on tracker ID or branch ID:

``` Preformatted
GET/v3/trackers/{trackerId}/working-sets
```

Usage

To list working-sets,

1. Use the GET/v3/trackers/{trackerId}/working-sets endpoint in Swagger.

2. Add the tracker or branch ID of the relevant tracker to the trackerID field.

3. The usage of the includeDeleted field is optional.

â—¦ If set to -- or to false , information on trackers deleted from the working-set are not listed in the response .

â—¦ If set to true, information is displayed even on the deleted trackers, if any, in the response.

4. Click Execute.

![](../../codebeamer/images/listWorkingSetsBranchId.png)

In the Server response section, Code 200 is displayed, that is, the API call has been executed successfully.

The Response body contains the following information about the listed trackers:

[TABLE]

Was this helpful?
