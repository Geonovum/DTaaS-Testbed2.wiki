To be able to consistently serve DCAT-AP-NL conformant metadata from a OGC API Records catalog we define a couple of extra rules.
These rules together form the DCAT-AP-NL profile for OGC API Records.

The implementation of the profile, including documentation and examples will be developed using the __OGC Building Blocks framework.__

The initial examples can be found here:  https://geonovum.github.io/bblock-dcat-ap-nl/bblock

## Profile parameter

A metadata records may have several different serialisations if various metadata standards (iso-19115, dcat-ap-nl, mobilityDCAT, ...)
The profile parameter will be used to distinguish between the different metadata 'flavours'.
For DCAT-AP-NL the uri 'http://modellen.geostandaarden.nl/dcat-ap-nl/' can be used


## Use of conformsTo

The conformsTo property is defined as optional in the code OGC API Records specification. To be able to identify that a record conforms to the DCAT-AP-NL implementation the conformsTo property will always be used.

```"conformsTo": [
    "http://www.opengis.net/spec/ogcapi-records-1/1.0/req/record-core",
    "http://modellen.geostandaarden.nl/dcat-ap-nl/"
  ],
  "properties": {
       ....
      }
```

# Patterns to be researched/decided

> From a linked data perspective it make sense to structure the metadata in 'fine grained' / atomic units.
This could translate in a pattern where Dataset, Distribution and Dataservice are individual /item records in a OGC API Records implementation

> From a current (ISO19115) metadata perspective /items would be structured as datasets with nested distributions/dataservices

Both patterns have pros and cons. So the current state of play is that we would like to research those patterns further to learn what works best.

DCAT metadata is structured in several different classes.

![DCAT Classes](https://github.com/Geonovum/DTaaS-Testbed2/blob/main/media/overzicht%20klassen.png)

ISO 19115 based metadata typically has the distribution information encoded in the same structure (with potentially using ISO 19119 to describe services)
![ISO 19115 structure](https://github.com/Geonovum/DTaaS-Testbed2/blob/main/media/ISO-19115-1-high-level-metadata-structure.png)

From these paradigms two potential patterns emerge for implementation in OGC API Records:

## Separation of Dataset, Distribution and Dataservice in individual /item records


We recognize that there is a need for an individual dcat:distributions to describe metadata. We want to be able to address individual dcat:distributions.
Therefore each dcat:distribution becomes a separate item in the Collection.

The dcat:distribution will have a link to a dcat:dataset item and if applicable a link to a dcat:dataservice item.

Dataset item:
```
{
    "type":"Feature",
    "conformsTo":[
        "http://www.opengis.net/spec/ogcapi-records-1/1.0/req/record-core",
        "http://modellen.geostandaarden.nl/dcat-ap-nl/"
    ],
    "id":"urn:xkdc:ds:nl.knmi::waarneemstations",
    "geometry":null,
    "properties":{
        "type": "dcat:Dataset",
        "distribution": "urn:xkdc:ds:nl.knmi::waarneemstations/5/Distribution",
...
 },
    "links":[
 {
            "type":"application/json",
            "rel":"distribution",
            "title":"A distribution of this dataset",
            "href":"[http://localhost:5000?f=json](http://localhost:5000/collections/catalog/items/urn:xkdc:ds:nl.knmi::waarneemstations?f=json)"
        },
        {
            "rel":"self",
            "type":"application/geo+json",
            "title":"This document as JSON",
            "href":"http://localhost:5000/collections/catalog/items/urn:xkdc:ds:nl.knmi::waarneemstations/Distribution?f=json"
        },
...
```
Distribution item:
```
{
    "type":"Feature",
    "conformsTo":[
        "http://www.opengis.net/spec/ogcapi-records-1/1.0/req/record-core",
        "http://modellen.geostandaarden.nl/dcat-ap-nl/"
    ],
    "id":"urn:xkdc:ds:nl.knmi::waarneemstations/Distribution",
    "geometry":null,
    "properties":{
        "type": "dcat:Distribution",
        "accessService": "urn:xkdc:ds:nl.knmi::waarneemstations/Dataservice",
        "accessURL":  "https://dataplatform.knmi.nl/catalog/datasets/index.html?x-dataset=waarneemstations&x-dataset-version=5",
        "applicableLegislation" : "http://data.europa.eu/eli/reg_impl/2023/138/oj",
...
```

see https://github.com/Geonovum/DTaaS-Testbed2/tree/main/dcat-ap-nl-profile/finegrained_items for an example how this would look.

A further implementation detail is the decision to split Datasets, Distributions and Dataservices in different Collections. Or to organize Collections 'thematically' and have Datasets, Distributions and Dataservices that belong together in the same Collection.

## Datasets with nested Distributions/Dataservices

The other (maybe more 'classic' viewpoint) would be to structure an /item as a dcat:Dataservice with nested information on Distributions and Dataservices.
This 'granularity' would be more in line with current Metadata catalog implementations. 

Nested Dataset with distribution item:
```
{
    "type":"Feature",
    "conformsTo":[
        "http://www.opengis.net/spec/ogcapi-records-1/1.0/req/record-core",
        "http://modellen.geostandaarden.nl/dcat-ap-nl/"
    ],
    "id":"urn:xkdc:ds:nl.knmi::waarneemstations",
    "geometry":null,
    "properties":{
        "type": "dcat:Dataset",
...

         "distributions" :[
           {
            "type": "dcat:Distribution",
            "accessURL":  "https://dataplatform.knmi.nl/catalog/datasets/index.html?x-dataset=waarneemstations&x-dataset-version=5",
            "applicableLegislation" : "http://data.europa.eu/eli/reg_impl/2023/138/oj"
           },
           {
            "type": "dcat:Distribution",
            "accessURL":  "https://another.distribution"
           }
...
         "dataservice":{
            "type": "dcat:Dataservice",
            "servesDataset": "urn:xkdc:ds:nl.knmi::waarneemstations",
            "conformsTo": "https://ogcapi.ogc.org/features/",
            "endpointDescription ": "http://localhost:5000/collections/knmi_meetstations",
...
   "links":[
        {
            "rel":"describes",
            "type":"application/json",
            "title":"Waarneemstations",
            "href":"https://api.dataplatform.knmi.nl/open-data/v1/datasets/waarneemstations/versions/5/files"
        },
        {
            "rel":"describes",
            "type":"download",
            "title":"Waarneemstations",
            "href":"https://another.distribution"
        },
        {
            "rel":"describes",
            "type":"application/json",
            "title":"Waarneemstations - Dataservice",
            "href":"http://localhost:5000/collections/knmi_meetstations/items"
        }
...
```
See https://github.com/Geonovum/DTaaS-Testbed2/tree/main/dcat-ap-nl-profile/classic_items for an example how this would look.

**Also, another more complete (BAG) example can be found in the repo as well: https://github.com/Geonovum/DTaaS-Testbed2/blob/main/dcat-ap-nl-profile/bag_example/bag.geojson**

When using this pattern the properties list should contain the mandatory DCAT attributes (like distribution.accessURL) which would then be also listed in the Links section. This way the applicable metadata on distributions and dataservices can be provided. (which would not be the case if distributions are only linked in the Links section)

## Use of Link templates

Link templates can be used to refer to other items for easy navigation (as described in de specification).
While it is technically possible to create links to several endpoints (that are not described by an OGC API Records item) we consider that an anti-pattern. So a link to a (wms, wfs) endpoint will also have a corresponding metadata in the properties section of the /item.

