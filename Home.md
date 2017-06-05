## 1. Introduction

The Open Collections Metadata Application Profile (OC MAP) was created to enhance access and discovery within UBC’s [Open Collections platform (OC)](https://open.library.ubc.ca/). It forms the basis for the data structure that underlies the [OC API](https://open.library.ubc.ca/docs).

### 1.1. Data Model
The OC MAP is built on the Digital Public Library of America Metadata Application Profile ([DPLA MAP](https://dp.la/info/developers/map/)) and the Europeana Data Model ([EDM](http://pro.europeana.eu/page/edm-documentation)). 

### 1.2. Namespaces

The OC MAP incorporates classes and elements from the following namespaces.

| Prefix    | Namespace                                                | Description                                                |
|-----------|----------------------------------------------------------|------------------------------------------------------------|
| cnt       | http://www.w3.org/2011/content#                          | Representing Content in RDF                                |
| dc        | http://purl.org/dc/elements/1.1/                         | Dublin Core Elements                                       |
| dcterms   | http://purl.org/dc/terms/                                | Dublin Core Terms                                          |
| dpla      | https://dp.la/info/developers/map/                       | DPLA Metadata Application Profile, version 4.0             |
| edm       | http://www.europeana.eu/schemas/edm/                     | Europeana Data Model, version 2.3                          |
| fi        | http://www.fao.org/fi/figis/devcon/fimes/doc/index.html# | Fisheries Metadata Element Set (FiMES)                     |
| rdf       | http://www.w3.org/1999/02/22-rdf-syntax-ns#              | Resource Description Framework Syntax                      |
| rdfs      | https://www.w3.org/2000/01/rdf-schema#                   | Resource Description Framework Schema                      |
| oa        | http://www.openannotation.org/spec/core/                 | Open Annotation Data Model                                 |
| oc        | http://open.library.ubc.ca/terms#                        | Open Collections Metadata Application Profile, version 1.0 |
| ore       | http://www.openarchives.org/ore/terms/                   | OAI-ORE terms vocabulary                                   |
| skos      | https://www.w3.org/2004/02/skos/                         | Simple Knowledge Organization System (SKOS)                |
| wgs84_pos | http://www.w3.org/2003/01/geo/wgs84_pos#                 | WGS84 Geo Positioning                                      |
| vivo      | https://vivoweb.org/ontology/core                        | VIVO-ISF Ontology, version 1.6                             |
