## 2.1 Alignment with other data models

The OC MAP is built on the foundations of the DPLA Metadata Application Profile (DPLA MAP) and the Europeana Data Model (EDM). For additional information, OC MAP users are encouraged to refer to the [DPLA MAP](https://dp.la/info/developers/map/) and the [EDM](http://pro.europeana.eu/page/edm-documentation). 

## 2.2. Core classes

Three core classes represent each item in Open Collections. A full description of each of these classes and its properties can be found in section 3.1.

| OC MAP Class      | Description                                                                                                                         |
|-------------------|-------------------------------------------------------------------------------------------------------------------------------------|
| oc:SourceResource | Represents an original object (e.g., a photographic print). Locally-defined subclass of dpla:SourceResource and edm:ProvidedCHO.    |
| oc:WebResource    | Represents an object’s digital surrogate (e.g., a scanned image). Locally-defined subclass of dpla:WebResource and edm:WebResource. |
| ore:Aggregation   | Connects an original object with its digital surrogate.                                                                             |

The core classes are highlighted in dark blue on the following image. Related context classes are displayed in grey. 


