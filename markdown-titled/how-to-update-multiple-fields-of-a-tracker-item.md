# How to update multiple fields of a tracker item

_Source HTML: dg_how_to_update_multiple_fields_of_tracker_item.html_

How to update multiple fields of a tracker item

Examples of this end point are going to use the Task tracker of PTC's Scrum.

Please create a 2 new custom fields in your tracker, one of them should be a integer custom field with 0 min and 10 max value, other one should be a choice field with option1, option2, and option3 choice options and also create a table field with 2 new column in your tracker, one of them should be a integer custom field with 0 min and 10 max value, other one should be a choice field with option1, option2, and option3 choice options.

Use the following JSON request:

``` Preformatted
{
  "fieldValues": [
    {
      "fieldId": 10001,
      "type": "IntegerFieldValue",
      "value": 4
    },
    {
      "fieldId": 1000,
      "type": "OptionChoiceFieldValue",
      "values": [ 2 ]
    }
  ],
  "tableValues": [
    {
      "fieldId": 1000000,
      "type": "TrackerItemTableFieldValue",
      "rows": [
        {
          "fieldValues": [
            {
              "fieldId": 1000001,
              "value": 4,
              "type": "IntegerFieldValue"
            },
            {
              "fieldId": 1000002,
              "type": "OptionChoiceFieldValue",
              "values": [ 1 ]
            }
          ]
        },
        {
          "fieldValues": [
            {
              "fieldId": 1000001,
              "value": 7,
              "type": "IntegerFieldValue"
            },
            {
              "fieldId": 1000002,
              "type": "OptionChoiceFieldValue",
              "values": [ 2 ]
            }
          ]
        }
      ]
    }
  ]
}
```

Was this helpful?
