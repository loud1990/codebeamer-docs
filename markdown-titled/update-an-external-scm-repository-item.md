# Update an External SCM Repository Item

_Source HTML: dg_update_an_external_scm_repository_item.html_

Update an External SCM Repository Item

This page describes the process of updating external SCM repository items via Swagger.

Introduction

A new endpoint is available to update an existing, external SCM repository items via Swagger:

``` Preformatted
PUT/v3/trackers/projects/{projectId}/repository/{repositoryId}
```

Usage

To update and external SCM repository item,

1. Use thePUT/v3/trackers/projects/{projectId}/repository/{repositoryId}endpoint in Swagger.

2. Add the Codebeamer project ID to theprojectIdfield.

3. Add the Codebeamer repository ID to therepositoryIdfield.

4. Provide the relevant details in theRequest body.

Example:

``` Preformatted_1
{
  "accessTokenId": 6326,
  "accessTokenName": "token_Test1",
  "accessTokenValue": "8C-2W-5Z-1P-7F",
  "enablePatchSynchronization": true,
  "name": "TestRepository",
  "ownerName": "CBTest",
  "projectName": "CB-Test-Project",
  "remoteApiUrl": "https://dev.azure.com",
  "repositoryName": "TestAzure",
  "scmType": "azurerepo",
  "secretId": 1
}
```

5. ClickExecute.

By clickingExecute, the existing external SCM repository for which the details are provided in theRequest bodyis updated if all the details are provided correctly.

If theRequest bodycontains any incorrect values, the API request fails.

Parameters of the Request Body

The following details need to be provided in theRequest body.

[TABLE]

[TABLE]

Was this helpful?
