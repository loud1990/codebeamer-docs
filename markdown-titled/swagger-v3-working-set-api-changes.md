# Swagger V3 Working Set API Changes

_Source HTML: dg_swagger_workingset_api_changes.html_

Swagger V3 Working Set API Changes

The new V3 version of our Swagger documented API has been introduced with the release of Codebeamer 10.0. The purpose of this page to describe the changes made and help users with the migration.

Endpoint Changes

Codebeamer Release 2.0

In Codebeamer release 2.0, a new endpoint has been introduced for updating either all the branches of a working set, or only the branches created from a selected list of trackers:

``` Preformatted
POST /v3/workingset/{id}/permission
```

[TABLE]

Request body format:

``` Preformatted
{
    "trackers": [],

    "permissions": [],

    "roles": []
}
```

Example:

``` Preformatted
   "trackers": [
        {
            "id": 7659,
            "name": "Bugs",
            "type": "TrackerReference"
        },
        {
            "id": 3458,
            "name": "Tasks",
            "type": "TrackerReference"
        }
    ],
    "roles": [
        {
            "id": 14,
            "name": "Project Admin",
            "type": "RoleReference"
        },
        {
            "id": 11,
            "name": "Developer",
            "type": "RoleReference"
        }
    ],
    "permissions": [
        {
            "id": 1,
            "name": "Item - View if Owner",
            "type": "TrackerPermissionReference"
        },
        {
            "id": 2,
            "name": "Item - Edit if Owner",
            "type": "TrackerPermissionReference"
        }
    ]
}
```

Was this helpful?
