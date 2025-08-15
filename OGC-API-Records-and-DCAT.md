# Best Practice OGC API Records implementation DTaaS-Testbed2

[[OGC-API-Records-and-DCAT/OGC-API-Records-routes]]


[[OGC-API-Records-and-DCAT/OGC-API-Records-dcat-schema]]


![OGC API Architecture](https://github.com/Geonovum/DTaaS-Testbed2/blob/main/media/resources-ogcapi.png)


__/collections__

This is the generic route that OGC API Records shares with OGC API Features (and some other OGC API's).
For OGC API Records it serves a list of Collection objects (see next route)

```
    {
    "links": [
        {    }
    ],
    "collections": [
        => cataloglist (see below)
    ],
    "linkTemplates": [
        {    }
    ]
    }
```

__/collections/{catalogId}__

The collection object is characterized by the value of itemType.
This can be either __'catalog'__ to indicate a nested list of records,
or __'record'__ to indicate a list of metadata items.

This record object has a number of properties that are comparable to a dcat:Catalog. 

```
{
      "id": "address",
      "title": "string",
      "description": "string",
      "links": [
        {        },
        {
          "href": "http://example.com/concepts/buildings.html",
          "rel": "describedby",
          "type": "text/html"
        }
      ],
      "extent": {
        "spatial": {        },
        "temporal": {        }
      },
      "itemType": "record"/"catalog",
      "crs": [
        "http://www.opengis.net/def/crs/OGC/1.3/CRS84",
        "http://www.opengis.net/def/crs/EPSG/0/4326"
      ],
      "created": "2019-08-24T14:15:22Z",
      "updated": "2019-08-24T14:15:22Z",
      "type": "Collection",
      "keywords": [
        "string"
      ],
      "themes": [
        {
          "concepts": [
            {
              "id": "string",
              "title": "string",
              "description": "string",
              "url": "http://example.com"
            }
          ],
          "scheme": "string"
        }
      ],
      "language": {
        "code": "string",
        "name": "string",
        "alternate": "string",
        "dir": "ltr"
      },
      "languages": [
        {
          "code": "string",
          "name": "string",
          "alternate": "string",
          "dir": "ltr"
        }
      ],
      "resourceLanguages": [
        {
          "code": "string",
          "name": "string",
          "alternate": "string",
          "dir": "ltr"
        }
      ],
      "externalIds": [
        {
          "scheme": "string",
          "value": "string"
        }
      ],
      "formats": [
        {
          "name": "string",
          "mediaType": "string"
        }
      ],
      "contacts": [
        {        }
      ],
      "license": "string",
      "rights": "string",
      "conformsTo": [
        "string"
      ],
      "recordsArrayName": "records",
      "records": [
        {}
      ],
      "linkTemplates": [
        {        }
      ],
      "defaultSortOrder": [
        {
          "field": "string",
          "direction": "asc"
        }
      ],
      "schemes": [
        {
          "scheme-id": "string",
          "namespace": "string",
          "resolver": {}
        }
      ]
    }
```

__/collections/{featureId}__ (OGC API Features)

Note that for the OGC API Features the collection objects itemType has the value 'feature'

```
"itemType": "feature"

```

__/collections/{catalogId}/items__

This route shows the collection (list) of metadata records in a certain catalog.
For (pragmatic) compatibility reasons the response object is similar to the OGC API Features object. Therefore the type is 'FeatureCollection'.

```
    {
  "type": "FeatureCollection",
  "features": [
    => individual item (see below)
  ],
  "links": [
    {    }
  ],
  "timeStamp": "2019-08-24T14:15:22Z",
  "numberMatched": 0,
  "numberReturned": 0,
  "linkTemplates": [  ]
    }
```

__/collections/{catalogId}/items/{itemId}__

This route shows the individual metadata items in a collection/catalog.
Again, for pragmatic and compatability reasons the type is 'Feature'. 
- The item can contain a geometry, but it can be a null geometry as well.
- The conformsTo key can be used to specify a standard the metadata item adheres to.
- Within the properties key, the actual metadata record (like a dcat:dataset) can be listed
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