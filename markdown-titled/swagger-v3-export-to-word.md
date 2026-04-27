# Swagger V3 Export to Word

_Source HTML: dg_swagger_v3_export_to_word.html_

Swagger V3 Export to Word

This page describes the process of exporting items to Word via Swagger.

Introduction

Since Codebeamer release 2.1, a new Export endpoint is available in Swagger to export tracker items to Word:

``` Preformatted
POST/v3/export/exportToWord
```

Using this endpoint, any tracker items can be exported to Word regardless of what is configured in the Export to Word workflow action.

Usage

To export the items of a tracker to Word,

1. Use the POST/v3/export/exportToWord endpoint in Swagger.

2. Add the relevant details to the Request body.

â—¦ Example:

``` Preformatted_2
{
  "currentItemAndItsChildren": true,
  "currentItemId": 1234,
  "exportTargetTrackerFolderId": 5679,
  "exportTargetTrackerId": 5678,
  "newVersion": true,
  "reportId": null,
  "wordFilename": "TestFileName",
  "wordTemplateName": "template-items-base.docx"
}
```

3. Click Execute. The jobId of the export is returned in the response.

![](../../codebeamer/images/exportToWord.jpg)

Clicking Execute triggers the file export by starting a background job which is indicated by a green pop-up notification displayed on the User Interface.

Once the background job is finished, clicking the name of the exported .docx file on the green pop-up notification, displayed on the bottom right of the screen, opens the target documentation type tracker or the target folder defined in the Request body.

To download the exported file, click the file name in the Document field.

4. Use the Background job GET/v3/job/{jobId} endpoint to retrieve and monitor the status of the export based on the jobId.

![](../../codebeamer/images/backgroundJob_Finished2.jpg)

Parameters of the Request Body

The following details need to be provided in the Request body.

[TABLE]

[TABLE]

[TABLE]

Since Codebeamer release 2.1, the Export to Word workflow action is available as well. For further information, see page [Export to Word Workflow Action](../../codebeamer/user_guide/ug_Export_to_Word_WFA.html#wwID0EHJNZ "Export to Word Workflow Action").

Was this helpful?
