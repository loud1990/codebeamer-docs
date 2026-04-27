# Project-Level Working-Set Information

_Source HTML: dg_swagger_projectlevel_workingset_information.html_

Project-Level Working-Set Information

Since Codebeamer release 2.0, a new endpoint is available in Swagger to get project-level information on a working-set:

``` Preformatted
GET/v3/projects/{projectId}/working-sets
```

All top-level working-sets are returned based on the provided project ID.

Usage

To get project-level working-set information,

1. Use the GET/v3/projects/{projectId}/working-sets endpoint in Swagger.

2. Add the project ID to the projectId field.

3. The usage of the includeDeleted field is optional.

â—¦ If set to -- or to false, working-sets deleted from the project are not listed in the response .

â—¦ If set to true, even the deleted working-sets, if any, are displayed in the response.

4. Click Execute.

![](../../codebeamer/images/projectLevelWorkingSetInformation.png)

In the Server response section, Code 200 is displayed, that is, the API call has been executed successfully.

The Response body contains the following information about the listed top-level working-sets:

[TABLE]

Was this helpful?
