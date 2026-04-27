# Modifying a Specific Field on a Tracker Item

_Source HTML: dg_modifying_specific_field.html_

Modifying a Specific Field on a Tracker Item

PUT /v3/items/{itemId}/fields can be used to change a specific field on a tracker item without providing the whole TrackerItem model.

This endpoint requires to handle the built-in fields as custom fields and provide them as FieldValue models.

Was this helpful?
