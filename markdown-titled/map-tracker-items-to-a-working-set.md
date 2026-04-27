# Map Tracker Items to a Working-Set

_Source HTML: dg_map_trackertoworkingset.html_

Map Tracker Items to a Working-Set

A new endpoint is available in Swagger to add trackers items to a working-set:

``` Preformatted
POST/v3/working-sets/items-mapping
```

Usage

To map a tracker to a working-set,

1. Use the POST/v3/working-sets/items-mapping endpoint in Swagger.

2. Add the relevant details to the Request body and click Execute. Example:

``` Preformatted_1
{
  "items": [
    {
      "id": 106274,
      "name": "tc1d",
      "type": "Testcase",
      "referenceData": {
        "suspectPropagation": "DO_NOT_PROPAGATE"
      },
      "testStepReuse": true
    }
  ],
  "targetWorkingSet": {
    "id": 668563,
    "name": "ws1",
    "type": "WorkingSetReference"
  }
}
```

The following details need to be provided in the Request body:

[TABLE]

![](../../codebeamer/images/1map_trackeritem_workingset.png)

In the Server response section, Code 200 is displayed, that is, the API call has been executed successfully.

Was this helpful?
