# Swagger v3 Background Job API Changes

_Source HTML: swaggerv3_backgroundjob_changes.html_

Swagger v3 Background Job API Changes

This topic explains the Swagger v3 background job API changes.

Create a Background Job to Update a Working-SetÂ 

Since Codebeamer release 22.04-SP1, a new endpoint is available to start a job that merges changes from the source working-set into the target working-set. This endpoint replaces the content of the specified target trackers.

URL

POST /v3/jobs/working-set-update

Request Body Example

``` Preformatted_1
{
  "projectBaselineId": 0,
  "source": {
    "id": 0,
    "name": "string",
    "type": "string"
  },
  "target": {
    "id": 0,
    "name": "string",
    "type": "string"
  },
  "trackers": [
    {
      "baselineId": 0,
      "cbql": "string",
      "tracker": {
        "id": 0,
        "name": "string",
        "type": "string"
      }
    }
  ]
}
```

Input Parameters

[TABLE]

Examples

Consider the following scenario:

â—¦ A default working-set with tracker ID 1234.

â—¦ A custom working-set with working-set ID 5678.

Merge all items from the default working-set into a custom working-set as follows.

``` Preformatted_1
{
  "target": {
    "id": 5678
  }
}
```

Merge only item1 and item2 from the default working-set into a custom working-set as follows.

``` Preformatted_1
{
  "target": {
    "id": 5678
  },
  "trackers": [
    {
      "cbql": "(summary = 'item1' OR summary = 'item2') AND tracker.id IN (1234) AND project.id IN (101)",
      "tracker": {
        "id": 1234
      }
    }
  ]
}
```

Merge all items from a custom working-set into the default working-set as follows.

``` Preformatted_1
{
  "source": {
    "id": 5678
  }
}
```

Merges changes from the parent working set to the child working setÂ 

[TABLE]

The following endpoint is available to start a job that merges changes from the source working set, that supports transient fields, to the target working set. This endpoint replaces the content of the specified target trackers. This endpoint support Omit Merge and Transient fields.

URL

POST /v3/jobs/workingSetUpdateWithTransientFields

Request Body Example

``` Preformatted_1
{
  "projectBaselineId": 0,
  "source": {
    "id": 0,
    "name": "string",
    "type": "string"
  },
  "target": {
    "id": 0,
    "name": "string",
    "type": "string"
  },
  "trackers": [
    {
      "baselineId": 0,
      "cbql": "string",
      "tracker": {
        "id": 0,
        "name": "string",
        "type": "string"
      }
    }
  ],
  "transientFields": [
    "string"
  ]
}
```

Input Parameters

[TABLE]

Omit Merge

The API handles the [Omit Merge](../../codebeamer/user_guide/ug_set_default_ref_settings.html#wwID0E2DSW "Setting Default Reference Settings Per Field") configuration. If the Omit Merge is configured in the source working set or the target working set, the field values will not be updated.

â—¦ Omit Merge is supported for following field types: Text, Wiki-Text, Choice (Options) including Status, Choice (Work-/Config-Items), Users, Groups, Roles, Members, Integer, Decimal, Duration, Date, Bool, Language, Country, Wiki Link/URL, Table.

Transient Fields

Transient fields are the defined fields for which the match will be based on the field name. If an item has updated in the source working set and has a transient field, after the execution, the transient field will be reset. The field must exist with this name in source and target working sets. The defined fields will be checked in all trackers of the working sets. All the fields with the defined name in the working sets work as transient fields.

Items without an update, retain the current value of the transient field(s).

â—¦ If it has no default value configuration, it is empty.

â—¦ Or it is updated with the configured default value.

â—¦ All field types are supported. Only Table type fields are not supported.

[TABLE]

â—¦ The transient fields will be defined as follows

``` Preformatted_2
{
 "source": {
        "id": 1234
 },
 "target": {
        "id": 5678
 },
 "transientFields": [
       "textField"
    ]
}
```

Additional Information

â—¦ The API makes sure that the same item hierarchy between both the working set, including, same items, and parent-child relationships.

â—¦ The associations are not copied.

â—¦ The comments are not copied.

â—¦ Calculated field values are not copied.

â—¦ The attachments are copied.

For example, consider the following:

â—¦ A parent working-set with tracker ID 1234.

â—¦ A child working-set with working-set ID 5678.

â—¦ In both the trackers, we have a field with the name textField.

Was this helpful?
