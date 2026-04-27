# Create a Tracker Item with Commonly Used Fields

_Source HTML: dg_create_tracker_item_with_commonly_used_fields.html_

Create a Tracker Item with Commonly Used Fields

Please use the following JSON request

``` Preformatted
{
  "name": "My first tracker item",
  "description": "I love this API",
  "storyPoints": 42,
  "startDate": "2018-11-19T15:13:34.223Z",
  "endDate": "2018-11-19T15:13:34.223Z",
  "estimatedMillis": 42000,
  "status": {
    "fieldId": 7,
    "type": "SingleOptionChoiceFieldValue",
    "value": 1
  },
  "priority": {
    "fieldId": 2,
    "type": "SingleOptionChoiceFieldValue",
    "value": 2
  },
  "severities": {
    "fieldId": 14,
    "type": "OptionChoiceFieldValue",
    "values": [3]
  },
  "assignees": [
    {
      "fieldId": 5,
      "type": "UserFieldValue",
      "value": 1
    }
  ]
}
```

Status / priority field only handles one option, because of that we need to use the SingleOptionChoiceFieldValue as a type of the field, value of the field is one of the ID of the available options, please check the '/v2/tracker/{trackerId}/field' API end point to see all values. In this case we want to set the status to New, which is ID 1, and set the priority to High, which is ID 2.

Severities is a multiple option field, it can handle multiple options, because of this we need to use the OptionChoiceFieldValue as a type of the field, values of the field is one or more of the IDs of the available options. In this case we want to set the Severities to Minor, which is ID 3

Tracker item can be assigned to multiple users, in this case use only on user with ID 1. Please note that user must be assigned to the project.

Was this helpful?
