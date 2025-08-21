# Best Practice OGC API Records implementation DTaaS-Testbed2

[[OGC-API-Records-routes]] 

Documentation about the routes of the API, the expected data structures and the differences between records and features.

---
[[OGC-API-Records-and-DCAT‐AP‐NL]]

Documentation about the dcat datastructures for the 
- /collections/{catalogId} route
- /collections/{catalogId}/items/{itemId} route


## Keyword search

OGC API Records Part 2: Facets is in draft (https://docs.ogc.org/DRAFTS/25-013.html) and specifies more advanced search and filter capabilities.

Basic search is supported in for example Pygeoapi using the q parameter. This is a keyword search within one collection.

The demo instance of pygeapi shows this behaviour: https://demo.pygeoapi.io/stable/collections/dutch-metadata/items?q=Warmte