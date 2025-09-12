Demo catalog: [https://digilab.geocat.live/ogcapi-records](https://digilab.geocat.live/ogcapi-records)

Reference Architecture Document: [https://geonovum.github.io/NLDT-Architectuur](https://geonovum.github.io/NLDT-Architectuur)

DCAT-AP-NL 3.0 Specification: [https://docs.geostandaarden.nl/dcat/dcat-ap-nl30/](https://docs.geostandaarden.nl/dcat/dcat-ap-nl30/)

Inventarisatie Architectuur Data Ecosystemen: [rapport Inventarisatie Architectuur Data Ecosystemen](https://www.geonovum.nl/uploads/documents/Eindrapport%20Inventarisatie%20Architectuur%20Data%20Ecosystemen%20tbv%20CDO%20IenW_0.pdf)

Data catalogue for testbed 2 by Triply (work in progress): https://nldt.triply.cc/NLDT/

-> there is also a nice tool from Zazuko, called SPEX (SPEX is designed to introspect data within SPARQL endpoints, leveraging the self-describing nature of RDF-based data to enhance your comprehension of the underlying schema.)

You can point SPEX to the Triply store like this: https://spex.zazuko.com/#/?sparqlEndpoint=https://api.nldt.triply.cc/datasets/NLDT/catalog/sparql&forceIntrospection=false&namedGraph

# Metadata supply and demand
In this section we can record which metadata are offered, and which metadata are needed, so that the data catalogue(s) can function optimally.

## Available metadata
Please list the Digital Twin resources (datasets, services, computational models, data catalogues, ...) for which you have metadata available, including a description of how the metadata can be obtained.

* [Goudappel Mobility Twin](https://mobilitytwin.goudappel.nl/) ([OGC API landing page](https://mobilitytwin.goudappel.nl/?f=json))

## Required metadata
Please list the Digital Twin resources (datasets, services, computational models, ...) for which you require metadata in the data catalogue.

## Available data 
* Goudappel/Dat.mobility (for Gineke, in Dutch)
   * data sets: verkeersintensiteiten op elk wegvlak in Nederland, voor alle modaliteiten (OV, auto, fiets, voetganger), op elk moment (datum & tijd), onder elke weersomstandigheid. Daarnaast kunnen het ook nog filteren op motief (woon-werk, school, winkel, ... )
   * processes:
       * uitsnede maken van een gebied t.b.v. de andere processen (mini-orchestration)
       * afsluiten van een weg -> nieuwe verkeersintensiteiten
    * we kunnen relatief snel de volgende functies toevoegen:
        * CO2 uitstoot per weg (erg simpel rekenmodel)
        * veiligheidsindicatoren per weg (26 stuks) (een pilot-versie)


* ...