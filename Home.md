# 1. Open Collections Metadata Application Profile (OC MAP)

## 1.1 Introduction

The Open Collections Metadata Application Profile (OC MAP) was created to enhance access and discovery within UBC’s [Open Collections platform (OC)](https://open.library.ubc.ca/). It forms the basis for the data structure that underlies the [OC API](https://open.library.ubc.ca/docs).

## 1.2 Alignment with other data models

The OC MAP is built on the foundations of the DPLA Metadata Application Profile (DPLA MAP) and the Europeana Data Model (EDM). For additional information, OC MAP users are encouraged to refer to the [DPLA MAP](https://dp.la/info/developers/map/) and the [EDM](http://pro.europeana.eu/page/edm-documentation). 

## 1.3 Namespaces

The OC MAP incorporates classes and elements from the following namespaces.

| Prefix | Namespace | Description |
|-----------|----------------------------------------------------------|------------------------------------------------------------|
| cnt | http://www.w3.org/2011/content# | Representing Content in RDF |
| dc | http://purl.org/dc/elements/1.1/ | Dublin Core Elements |
| dcterms | http://purl.org/dc/terms/ | Dublin Core Terms |
| dpla | https://dp.la/info/developers/map/ | DPLA Metadata Application Profile, version 4.0 |
| edm | http://www.europeana.eu/schemas/edm/ | Europeana Data Model, version 2.3 |
| fi | http://www.fao.org/fi/figis/devcon/fimes/doc/index.html# | Fisheries Metadata Element Set (FiMES) |
| rdf | http://www.w3.org/1999/02/22-rdf-syntax-ns# | Resource Description Framework Syntax |
| rdfs | https://www.w3.org/2000/01/rdf-schema# | Resource Description Framework Schema |
| oa | http://www.w3.org/ns/oa# | The Web Annotation Data Model |
| oc | http://open.library.ubc.ca/terms# | Open Collections Metadata Application Profile, version 1.0 |
| ore | http://www.openarchives.org/ore/terms/ | OAI-ORE terms vocabulary |
| skos | https://www.w3.org/2004/02/skos/ | Simple Knowledge Organization System (SKOS) |
| wgs84_pos | http://www.w3.org/2003/01/geo/wgs84_pos# | WGS84 Geo Positioning |
| vivo | https://vivoweb.org/ontology/core | VIVO-ISF Ontology, version 1.6 |


## 1.4 Core classes

Three core classes represent each item in Open Collections. A full description of each of these classes and its properties can be found in section 3.1.

| OC MAP Class | Description |
|-------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| **[oc:SourceResource](https://github.com/ubc-library/metadata-application-profile/wiki/2.-OC-MAP-Classes-and-Properties#211-ocsourceresource)** | Represents an original object (e.g., a photographic print). Locally-defined subclass of dpla: SourceResource and edm:ProvidedCHO. |
| **[oc:WebResource](https://github.com/ubc-library/metadata-application-profile/wiki/2.-OC-MAP-Classes-and-Properties#212-ocwebresource)** | Represents an object’s digital surrogate (e.g., a scanned image). Locally-defined subclass of dpla:WebResource and edm:WebResource. |
| **[ore:Aggregation](https://github.com/ubc-library/metadata-application-profile/wiki/2.-OC-MAP-Classes-and-Properties#213-oreaggregation)** | Connects an original object with its digital surrogate. |

The core classes are highlighted in dark blue on the following image. Related context classes are displayed in grey. 

[[[/images/oc_core_classes.png|core classes img]]](https://github.com/ubc-library/metadata-application-profile/wiki/images/oc_core_classes.png)

## 1.5 Other local classes

Eight locally-defined classes contain additional descriptive and administrative metadata. A full description of each of these classes and its properties can be found in section 3.1.

Five of these classes represent specific subtypes of original resources.

| Class | Usage |
|---------------------------|----------------------------------------------------------------------------|
| [**oc:ArtifactDescription**](https://github.com/ubc-library/metadata-application-profile/wiki/2.-OC-MAP-Classes-and-Properties#221-ocartifactdescription) | Describes three-dimensional artifacts, such as Epigraphic Squeezes. |
| [**oc:FieldNotesDescription**](https://github.com/ubc-library/metadata-application-profile/wiki/2.-OC-MAP-Classes-and-Properties#224-ocfieldnotesdescription) | Describes field notes, such as Fisheries Field Records. |
| [**oc:MediaDescription**](https://github.com/ubc-library/metadata-application-profile/wiki/2.-OC-MAP-Classes-and-Properties#226-ocmediadescription) | Describes media, including television episodes. |
| [**oc: PublicationDescription**](https://github.com/ubc-library/metadata-application-profile/wiki/2.-OC-MAP-Classes-and-Properties#227-ocpublicationdescription) | Describes publications, including Theses & Dissertations. |
| [**oc:ThesisDescription**](https://github.com/ubc-library/metadata-application-profile/wiki/2.-OC-MAP-Classes-and-Properties#228-octhesisdescription) | Describes theses and dissertations. Subclass of oc:PublicationDescription. |

Two more classes provide additional contextual information about Fisheries Field Records, and may be used with oc: FieldNotesDescription.

| Class | Usage |
|--------------------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [**oc:DataDescription**](https://github.com/ubc-library/metadata-application-profile/wiki/2.-OC-MAP-Classes-and-Properties#222-ocdatadescription) | Used with oc:FieldNotesDescription. Describes data contained in field notes. E.g.: Connects a Fisheries Field Record with a corresponding fish specimen and its collector. |
| [**oc:GeographicDescription**](https://github.com/ubc-library/metadata-application-profile/wiki/2.-OC-MAP-Classes-and-Properties#225-ocgeographicdescription) | Used with oc:FieldNotesDescription. Indicates the location where field notes data were collected. E.g.: Indicates the location where a corresponding fish specimen was collected. |

A final local class contains administrative metadata used for digital preservation.

| Class | Usage |
|------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------------|
| [**oc:DigitalPreservation**](https://github.com/ubc-library/metadata-application-profile/wiki/2.-OC-MAP-Classes-and-Properties#223-ocdigitalpreservation) | Connects a digital surrogate (oc:WebResource) with a corresponding Archival Information Package (AIP). Acts as a link between ContentDM and Archivematica. |

## 1.6 Annotation classes

Like the DPLA MAP, the OC MAP uses the [W3C’s February 2013 Open Annotation Data Model](http://www.openannotation.org/spec/core/20130208/index.html) to represent annotations (superseded February 23, 2017 by the [W3C Web Annotation Data Model](https://www.w3.org/TR/2017/REC-annotation-model-20170223/)). All annotations are contained in the locally-defined class oc:AnnotationContainer, and the property oc:annotation is used to identify an annotation containing the full text associated with a resource.  This usage is illustrated in Figure 2, below. For more information on use of the Open Annotation model, users should consult Appendix A of the [DPLA Metadata Application Profile, v4](https://dp.la/info/wp-content/uploads/2015/03/MAPv4.pdf)

[[[/images/annotation.png|annotation class img]]](https://github.com/ubc-library/metadata-application-profile/wiki/images/annotation.png)

| Class | Usage |
|------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------|
| [**oc:AnnotationContainer**](https://github.com/ubc-library/metadata-application-profile/wiki/2.-OC-MAP-Classes-and-Properties#241-ocannotationcontainer) | This locally-created container class brings together multiple annotations that apply to an item. It also provides access to the full text of an item. |
| [**oa:Annotation**](https://github.com/ubc-library/metadata-application-profile/wiki/2.-OC-MAP-Classes-and-Properties#242-oaannotation) | The class for annotations from the Open Annotation Data Model. |
| [**cnt:ContentAsText**](https://github.com/ubc-library/metadata-application-profile/wiki/2.-OC-MAP-Classes-and-Properties#243-cntcontentastext) | Used in conjunction with oa:Annotation to embed text. |

## 1.7 Data Model Changes

The OC Data Model will be updated periodically as needed. If you have a change request, please submit a ticket at http://helpdesk.library.ubc.ca/lsit/app-web/ (select "Digital Programs and Services" category).