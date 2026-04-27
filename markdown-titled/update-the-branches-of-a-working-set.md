# Update the Branches of a Working-Set

_Source HTML: dg_update_workingset_branches.html_

Update the Branches of a Working-Set

A new endpoint has been introduced for updating either all the branches of a working set, or only the branches created from a selected list of trackers:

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
