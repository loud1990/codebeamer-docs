# Association Operations

_Source HTML: 16950169.html_

Association Operations

Creating an association

POST /v3/associations endpoint can be used to create an association between Codebeamer entities.

An example request body:

``` Preformatted
{
  "name": "Example Association",
  "description": "Example desc",
  "descriptionFormat": "PlainText",
  "from": {
    "id": 2864366,
    "name": "Item 1",
    "type": "TrackerItemReference"
  },
  "to": {
    "id": 2864386,
    "name": "Item 2",
    "type": "TrackerItemReference"
  },
  "type": {
    "id": 1,
    "name": "depends",
    "descriptionFormat": "PlainText"
  },
  "propagatingSuspects": true,
  "biDirectionalPropagation": true,
  "propagatingDependencies": true
}
```

This will create a depends on type association between two tracker items.

Checking out the [Association API documentation](https://codebeamer.com/cb/v3/swagger/editor.spr#/Association/createAssociation) you can notice that the from and to properties are AbstractReference models:

![](../../codebeamer/images/16950169_1621590275123.png)

It means that not only tracker items, but any reference type can be provided or an optional url parameter can be created for general URL type associations.

Please check our [Inheritance and abstract models](../../codebeamer/developers_guide/11631742.html#wwID0ETCXGB "Inheritance and Abstract Models") page for more detailed information.

Getting the association types

GET /v3/associations/types can be used to acquire the available types of an association.

Example response:

``` Preformatted
[
  {
    "id": 1,
    "name": "depends",
    "descriptionFormat": "PlainText"
  },
  {
    "id": 2,
    "name": "parent",
    "descriptionFormat": "PlainText"
  },
  {
    "id": 3,
    "name": "child",
    "descriptionFormat": "PlainText"
  },
  ...
]
```

Was this helpful?
