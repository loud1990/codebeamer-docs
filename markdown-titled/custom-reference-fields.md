# Custom Reference Fields

_Source HTML: dg_custom_reference_field.html_

Custom Reference Fields

GET /v3/trackers/{trackerId}/fields/1002

``` Preformatted
 {
    "id": 1002,
    "name": "System",
    "description": "System which caused the Defect",
    "type": "TrackerItemChoiceField",
    "hidden": false,
    "valueModel": "ChoiceFieldValue<TrackerItemReference>",
    "mandatoryInStatuses": [],
    "multipleValues": false,
    "referenceType": "TrackerItemReference"
  },
```

This field needs ChoiceFieldValue\<TrackerItemReference\> valueModel so we will need to put a TrackerItemReference into ChoiceFieldValue:

``` Preformatted
{
      "fieldId": 1002,
      "name": "System",
      "type": "ChoiceFieldValue",
      "values": [ <TrackerItemReferences> ]
    },
```

To get the available options choice fields we can call the GET /v3/items/{itemId}/fields/{fieldId}/options endpoint.

![](../../codebeamer/images/11375769_1596631733763.png)

GET /v3/items/{itemId}/fields/1002/options

``` Preformatted
{
  "page": 1,
  "pageSize": 25,
  "total": 2,
  "references": [
    {
      "id": 2750873,
      "name": "Rocket Science",
      "type": "TrackerItemReference"
    },
    {
      "id": 2750874,
      "name": "Warp System",
      "type": "TrackerItemReference"
    }
  ]
}
```

The customFields item:

``` Preformatted
"customFields": [
    {
      "fieldId": 1002,
      "name": "System",
      "values": [
        {
          "id": 2750873,
          "name": "Rocket Science",
          "type": "TrackerItemReference"
        },
      ],
      "type": "ChoiceFieldValue"
    }
]
```

Was this helpful?
