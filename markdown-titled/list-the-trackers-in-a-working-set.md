# List the Trackers in a Working-Set

_Source HTML: dg_swagger_list_trackers_in_workingset.html_

List the Trackers in a Working-Set

Since Codebeamer release 2.0, a new endpoint is available in Swagger to list the trackers of a working-set:

``` Preformatted
GET/v3/working-sets/{workingSetId}/trackers
```

Usage

To list the trackers of a working-set,

1. Use the GET/v3/working-sets/{workingSetId}/trackers endpoint in Swagger.

2. Add the working-set ID to the workingSetId field.

3. The usage of the includeDeleted is optional.

â—¦ If set to -- or to false , trackers deleted from the working-set are not listed in the response.

â—¦ If set to true, even the deleted trackers, if any, are displayed in the response.

4. Click Execute.

![](../../codebeamer/images/listTrackersWorkingSet.png)

In the Server response section, Code 200 is displayed, that is, the API call has been executed successfully.

The Response body contains the following information about the listed trackers:

[TABLE]

Was this helpful?
