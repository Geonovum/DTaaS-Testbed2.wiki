The basic structure of an __/collections/{catalogId}/items/{itemId}__ response is:

```
    {
    "id": "string",
    "type": "Feature",
    "time": {},
    "geometry": {},
    "conformsTo": [
        "string"
    ],
    "properties": {
        "type": "dcat:Dataset",
        "title": "A Dataset",
        "description": "..."
        ...
     },
    "links": [
        {    }
    ],
    "linkTemplates": [  ]
    }
```