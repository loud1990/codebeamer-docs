# Tracker Item Operations

_Source HTML: 11375769.html_

Tracker Item Operations

Getting a List of Tracker Items in a Tracker

GET /v3/trackers/{trackerId}/items will return a list of tracker item references in a specific tracker.

Response example:

``` Preformatted
{
  "page": 1,
  "pageSize": 25,
  "total": 9,
  "itemRefs": [
    {
      "id": 1042,
      "name": "Bug for \"Weight transfer Test\"",
      "type": "TrackerItemReference"
    },
    {
      "id": 1041,
      "name": "Bug for \"Suspension Test\"",
      "type": "TrackerItemReference"
    },
    {
      "id": 1040,
      "name": "Bug for \"Driving range must be 1000km or more Test\"",
      "type": "TrackerItemReference"
    },
    ...
  ]
}
```

Was this helpful?
