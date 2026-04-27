# Create a Tracker Item with Custom Table Field

_Source HTML: dg_create_tracker_item_20_with_custom_table_field.html_

Create a Tracker Item with Custom Table Field

Please create a table field with 2 new column in your tracker, one of them should be a integer custom field with 0 min and 10 max value, other one should be a choice field with option1, option2, and option3 choice options

Use the following JSON request to create a tracker item

``` Preformatted
{
  "name": "My first tracker item with table field",
  "description": "I love this API",
  "tableValues": [
    {
      "fieldId": 1000000,
      "type": "TrackerItemTableFieldValue",
      "rows": [
        {
          "fieldValues": [
            {
              "fieldId": 1000001,
              "value": 5,
              "type": "IntegerFieldValue"
            },
            {
              "fieldId": 1000002,
              "type": "OptionChoiceFieldValue",
              "values": [ 1, 2 ]
            }
          ]
        },
        {
          "fieldValues": [
            {
              "fieldId": 1000001,
              "value": 6,
              "type": "IntegerFieldValue"
            },
            {
              "fieldId": 1000002,
              "type": "OptionChoiceFieldValue",
              "values": [ 3 ]
            }
          ]
        }
      ]
    }
  ]
}
```

Field ID is depends on your tracker layout, it might be differ from the example above, please check the '/v2/tracker/{trackerId}/field' API end point to get the valid ID.

Because of the table can handle multiple rows we need to create a TrackerItemTableFieldValue container with rows. First column is a integer field with 1000001, type is set to to IntegerFieldValue, value is set to 5. In case you want to trigger a validation message, please set the value 11 or more. Second column is a choice option column, type is set to optionChoiceFieldValue, value is set to IDs of option1 and option3.

Was this helpful?
