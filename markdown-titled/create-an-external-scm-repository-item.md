# Create an External SCM Repository Item

_Source HTML: dg_CreateExternalSCMRepositoryItem.html_

Create an External SCM Repository Item

This page describes the creation of external SCM repository items via Swagger.

Introduction

A new endpoint is available to create external SCM repository items via Swagger:

``` Preformatted
POST/v3/trackers/projects/{projectId}/repository
```

Usage

To create an external SCM repository item,

1. Use the POST/v3/trackers/projects/{projectId}/repository endpoint in Swagger.

2. Add the Codebeamer project ID to the projectId field.

3. Provide the relevant details in the Request body.

Example:

``` Preformatted_1
{
  "accessTokenId": 6326,
  "accessTokenName": "token_Test",
  "accessTokenValue": "test453-124fb4tb",
  "enablePatchSynchronization": true,
  "name": "TestRepository",
  "ownerName": "CBTest",
  "projectName": "CB-Test-Project",
  "remoteApiUrl": "https://dev.azure.com",
  "repositoryName": "TestAzure",
  "scmType": "azurerepo",
  "secretId": 2
}
```

4. Click Execute.

By clicking Execute, the new external SCM repository is created if all the details are provided correctly.

If the Request body contains any incorrect values, the API request fails.

Parameters of the Request Body

The following details need to be provided in the Request body.

[TABLE]

[TABLE]

Was this helpful?
