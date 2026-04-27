# Retrieve the List of Child Tracker Items

_Source HTML: dg_retrieving_list_of_child_tracker_items.html_

Retrieve the List of Child Tracker Items

Using the GET /v3/items/{itemId}/children endpoint will retrieve the current list of child items:

``` Preformatted
{
  "page": 1,
  "pageSize": 25,
  "total": 3,
  "itemRefs": [
    {
      "id": 54220,
      "name": "Find Radio Station Test",
      "type": "TrackerItemReference"
    },
    {
      "id": 54222,
      "name": "Scan Radio Station Test",
      "type": "TrackerItemReference"
    },
    {
      "id": 54223,
      "name": "Select Radio Station Test",
      "type": "TrackerItemReference"
    }
  ]
}
```

Was this helpful?
