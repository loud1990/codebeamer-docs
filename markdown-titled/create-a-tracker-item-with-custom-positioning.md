# Create a Tracker Item with Custom Positioning

_Source HTML: dg_create_tracker_item_with_custom_positioning.html_

Create a Tracker Item with Custom Positioning

Since Codebeamer 9.3.0 two optional parameters were introduced: referenceItemId and position. Using these parameters you can define the relative position of and item against a reference item. When you create an item you can send a POST request to '/v2/tracker/{trackerId}/item?referenceItemId=1&position=AFTER'. This will position your newly created item right after the reference item having id: 1.

Was this helpful?
