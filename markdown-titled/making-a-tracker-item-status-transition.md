# Making a Tracker Item Status Transition

_Source HTML: dg_making_tracker_item_status_transition.html_

Making a Tracker Item Status Transition

Finding out the fieldId of status field using GET /v3/trackers/{trackerId}/fields

``` Preformatted
[
  {
    "id": 0,
    "name": "ID",
    "type": "FieldReference",
    "trackerId": 4308
  },
  ...
  {
    "id": 7,
    "name": "Status",
    "type": "FieldReference",
    "trackerId": 4308
  }
  ...
]
```

As next step let's get the field definition via GET /v3/trackers/{trackerId}/fields/7

``` Preformatted
{
  "id": 7,
  "name": "Status",
  "type": "OptionChoiceField",
  "hidden": false,
  "valueModel": "ChoiceFieldValue<ChoiceOptionReference>",
  "mandatoryInStatuses": [],
  "multipleValues": false,
  "options": [
    {
      "id": 0,
      "name": "Unset",
      "type": "ChoiceOptionReference"
    },
    {
      "id": 1,
      "name": "New",
      "type": "ChoiceOptionReference"
    },
    {
      "id": 2,
      "name": "Suspended",
      "type": "ChoiceOptionReference"
    },
    {
      "id": 3,
      "name": "In progress",
      "type": "ChoiceOptionReference"
    },
    {
      "id": 4,
      "name": "Partly completed",
      "type": "ChoiceOptionReference"
    },
    {
      "id": 5,
      "name": "Completed",
      "type": "ChoiceOptionReference"
    },
    {
      "id": 6,
      "name": "To Verify",
      "type": "ChoiceOptionReference"
    },
    {
      "id": 7,
      "name": "InQA",
      "type": "ChoiceOptionReference"
    }
  ],
  "trackerItemField": "status",
  "referenceType": "ChoiceOptionReference"
}
```

[TABLE]

So we'll need to construct a ChoiceFieldValue\<ChoiceOptionReference\> as valueModel for the update, check [Tracker item operations](../../codebeamer/developers_guide/11375769.html#wwID0EIX1GB "Tracker Item Operations") for details.

![](../../codebeamer/images/11375769_1596636357994.png)

So the final request body:

``` Preformatted
{
  "fieldValues": [
    {
      "fieldId": 7,
      "name": "Status",
      "values": [
        {
          "id": 3,
          "name": "In progress",
          "type": "ChoiceOptionReference"
        }
      ],
      "type": "ChoiceFieldValue"
    }
  ]
}
```

It will update only the provided field values and keep every other field as they are.

Was this helpful?
