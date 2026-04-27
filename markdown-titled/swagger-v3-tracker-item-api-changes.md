# Swagger V3 Tracker Item API Changes

_Source HTML: 8042381.html_

Swagger V3 Tracker Item API Changes

From Codebeamer 10.0 we introduced our new V3 version of our Swagger documented API. The purpose of this page to introduce you to the changes we've made and help you with the migration.

Affected URI-s

To standardise the way how you can interact with the tracker item related endpoints. We had to change some models, input and output parameters. Each change is described below.

The following endpoints will accept TrackerItem model instead of the action specific ones:

â€¢ POST /tracker/{trackerId}/item

â€¢ POST /tracker/{trackerId}/item/{parentItemId}

â€¢ PUT /item/{itemId}

The following endpoints are interacting with tracker item fields, so internal changes were introduced in the input model:

â€¢ PUT /item/{itemId}/field

â€¢ PUT /item/{itemId}/field/table/{tableFieldId}

The following endpoints are producing TrackerItem model, therefore the response model will change:

â€¢ POST /tracker/{trackerId}/item

â€¢ GET /item/{itemId}

â€¢ PUT /item/{itemId}

â€¢ DELETE /item/{itemId}

â€¢ GET /item

â€¢ POST /item

â€¢ POST /items

â€¢ PUT /item/{itemId}/field

â€¢ PUT /item/{itemId}/field/table/{tableFieldId}

New valueModel attribute was added to the AbstractField model, so the return values of the following endpoints will change:

â€¢ GET /tracker/{trackerId}/field

â€¢ GET /tracker/{trackerId}/field/{fieldId}

The following endpoints have been removed:

â€¢ POST /tracker/{trackerId}/item/{parentItemId}

Model changes

Reference models

In V2 there were inconsistent usages of ReferenceField and Reference models. In V3 only Reference models are use for referencing a tracker item, repository, user, etc.

Three models were deleted:

â€¢ GroupReferenceField - use GroupReference instead.

â€¢ RoleReferenceField - use RoleReference instead.

â€¢ UserReferenceField - use UserReference instead.

Field value models

In V2 there were 3 concepts regarding to a tracker field:

â€¢ Field model: for getting the metadata of a field (type, id, hidden, etc.).

â€¢ FieldReference model: for getting value information of a field on a tracker item (value, uri, etc.)

â€¢ FieldValue model: for updating a value of a field on a tracker item.

In V3 we combined the field value related models:

â€¢ Field model: for getting the metadata of a field (type, id, hidden, etc.) + FieldValue model information.

â€¢ FieldValue model: for getting and updating a value of a field on a tracker item.

Now the FieldValue model has the combined properties:

â€¢ fieldId - id of the field (required).

â€¢ type - type of the FieldValue model (required).

â€¢ uri - uri of the retrieved reference.

â€¢ name - name of the field.

â€¢ value or values based on the type - the value or reference contained by the field.

Choice field models

Value model

Choice field models have been standardized in a way that all of them accepts and produces a ChoiceFieldValueModel which should be populated with the proper reference values.

For example:

``` Preformatted
"assignedTo": {
        "fieldId": 5,
        "values": [
            {
                "id": 2469,
                "type": "UserReference"
            }
        ],
        "type": "ChoiceFieldValue"
    }
```

The "assigned to" field is a choice field which contains user references.

Field reference

To identify which type of reference you should provide, all the choice Field models contain a referenceType attribute.

For example:

``` Preformatted
{
    "id": 5,
    "name": "Assigned to",
    "type": "UserChoiceField",
    "hidden": false,
    "valueModel": "ChoiceFieldValue",
    "multipleValues": true,
    "referenceType": "UserReference"
  }
```

As you can see, this is a user choice field which will produce and accept a ChoiceFieldValue with UserReference.

Table field models

All table field models have been standardised to use a simple array of arrays of FieldValue model structure.

Eg.: PUT /v2/item/{itemId}/field/table/{tableFieldId} is now able to consume the FieldValues coming from the TrackerItem model, you don't have to construct a TrackerItemTableRowFieldValue.

[TABLE]

Endpoint changes

Create/Move tracker item into a specific position in the tracker outline

In Swagger V3 we have introduced a new BELOW keyword as position parameter in the following endpoints:

â€¢ POST /v3/trackers/{trackerId}/items

â€¢ PUT /v3/items/{itemId}}}

To create a child item you have two options in V3 using the POST /v3/trackers/{trackerId}/items endpoint:

â€¢ ?parentItemId={parent item id} - To define the parent in the tracker outline.

â€¢ ?referenceItemId={parent item id}&position=BELOW - This way you can define a reference item and create an item below that in the outline. The difference is that here you can use different positions like BEFORE and AFTER related to the reference item.

To move an item you have also two options:

â€¢ PUT /v3/items/{itemId}?referenceItemId={parent item id}&position=BELOW - Using the referenceItemId and position parameters similarly as described in the create section.

â€¢ PUT /v3/items/{itemId}/fields - To update the parent reference on an item.

The POST /tracker/{trackerId}/item/{parentItemId} has been removed to decrease the redundancy of the API.

In details

Reference changes

[TABLE]

Field value changes

[TABLE]

Choice field value changes

[TABLE]

Tracker field list model example

[TABLE]

Tracker item model example

[TABLE]

Was this helpful?
