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
* Analyze
   * Process (let op: laden duurt soms lang; service staat niet standaard aan) :
       * type: dcat:Dataservice
       * title: Woning binnen 300m van koele plek
       * endpointUrl: https://apim-dtp-001.azure-api.net/beleidsnormen/demo/processes/regel_300
       * endpointDescription: https://apim-dtp-001.azure-api.net/beleidsnormen/demo/
       * location: `[[4.67736084590127, 51.8204008398723],[4.71344815000484, 51.8233087171199],  [4.74886437863516, 51.8220711451202],  [4.76503539960934, 51.8163500874578],  [4.77209159938877, 51.8153190861215],  [4.78535488712952, 51.815198389426],  [4.80797825259738, 51.8184647819809],  [4.83507807655815, 51.8192449920167],  [4.87124593097793, 51.8175856170999],  [4.88332290332668, 51.8186273960199],  [4.88464251270353, 51.8164713963199],  [4.85966726759053, 51.8026843445185],  [4.84598433641338, 51.7987569542943],  [4.83610844139456, 51.7978390951367],  [4.80687568175836, 51.8003362849253],  [4.79719413861573, 51.7997699630834],  [4.77353901821963, 51.7933243342283],  [4.75523967160339, 51.7816114039717],  [4.74077000027002, 51.7588182055494],  [4.71728133577913, 51.7438190530766],  [4.69326289476171, 51.7322816245821],  [4.68159758953491, 51.7284187264631],  [4.6752225921287, 51.7242093888306],  [4.62040388255932, 51.7141235502658],  [4.63163330924756, 51.7455584205478],  [4.62634265514276, 51.7636173599027],  [4.62749734917489, 51.7821635388916],  [4.62122157602309, 51.8008036802427],  [4.63833041468094, 51.8039934453503],  [4.66500509751693, 51.8196969729068],  [4.67736084590127, 51.8204008398723]]`
* ...