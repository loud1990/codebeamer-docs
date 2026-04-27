# Creating a Tracker Item With Attachments in Description

_Source HTML: 7345157.html_

Creating a Tracker Item With Attachments in Description

Create the tracker item with all fields and with dummy description

In order to add files into description we need to attach them to the tracker item. So first we need to create the item.

Endpoint:

POST /v2/tracker/{trackerId}/item

Request body:

``` Preformatted
{
  "name": "My first tracker item",
  "description": "To update later.",
  "descriptionFormat": "Wiki" or "Html",
  "status": {
    "fieldId": 7,
    "type": "integer",
    "value": 1
  }
}
```

Response:

``` Preformatted
{
  "id": {trackerItemId},
  "uri": "/item/{trackerItemId}",
  "name": "My first tracker item",
  "type": "TrackerItem",
  "version": 1,
  "description": "To update later.",
...
```

Upload the attachments under the newly created tracker item

Endpoint:

POST /v2/item/{trackerItemId}/attachment -H "accept: application/json" -H "Content-Type: multipart/form-data" -F "attachments=@{attachmentName};type=application/zip"

Response:

``` Preformatted
[
  {
    "id": {attachmentId},
    "uri": "/attachment/{attachmentId}",
    "version": 1,
    "name": "{attachmentName}",
    "size": 7073,
    "md5": "3061BCC57937B92F78C8A0FF233DBCE3",
    "modifiedAt": "2019-08-21T14:34:36",
    "modifier": {
      "id": 1,
      "uri": "/user/1",
      "name": "bond",
      "type": "UserReference"
    }
  }
]
```

Update the description based on the attachment information (Wiki)

After uploading all the attachments you can compose your description using the attachmentName-s and attachmentId-s.

Endpoint:

PUT /v2/item/{trackerItemId}/field

Request body:

``` Preformatted
{
  "fieldValues": [
    {
      "fieldId": 80,
      "type": "TextFieldValue",
      "value": "My attachment: [{attachmentName}|{baseUrl}/displayDocument/{attachmentName}?task_id={trackerItemId}&artifact_id={attachmentId}]"
    }
  ]
}
```

Update the description based on the attachment information (HTML)

After uploading all the attachments you can compose your description using the attachmentName-s and attachmentId-s.

Endpoint:

PUT /v2/item/{trackerItemId}/field

Request body:

``` Preformatted
{
  "fieldValues": [
    {
      "fieldId": 80,
      "type": "TextFieldValue",
      "value": "My attachment: <a href=\"{baseUrl}/displayDocument/{attachmentName}?task_id={trackerItemId}&artifact_id={attachmentId}\">{attachmentName}</a>"
    }
  ]
}
```

Was this helpful?
