### Introduction

Welcome to the PunkCore wiki. PunkCore is a Dublic Core Application Profile (DCAP) in progress for the description of the culture of Punk, including its music, its places, its fashion, its artistic expression through film and art, and its artifacts such as fliers, patches, buttons, and other ephemera. It's aim is to be simple and accessible for the casual user interested in documenting their Punk collection while also allowing for more granular description for the expert user.

The materials described by PunkCore potentially represent all formats, from traditional print publications to DIY zines, posters, fliers, photographs, sound recordings, video recordings, and three-dimensional objects. Because of the DIY nature of the Punk movement and general atmosphere of the music scene, many materials were not mass produced and could have unique format or preservation challenges which should be expressed in the metadata.

The user tasks PunkCore is designed to support are based on tasks outlined in Functional Requirements for Bibliographic Records (FRBR). These tasks are:
* Find – users should be able to discover Punk resources in local and/or aggregated databases and catalogs through searches based on attributes of Punk materials. These attributes could include: title, creator, contributor, date,
medium, and genre.
* Identify – users should be able to confirm that they have found the particular Punk resource they are seeking by differentiating it from similar resources. 
* Select – users should be able to select a resource that conforms to their needs based on language, format, content, etc. 
* Obtain – users should ultimately be able to use the metadata to access a resource, either via loan or purchase, or by visiting an archive or website. 

PunkCore is not intended to fully describe musical works. Ontologies have already been developed that richly capture musical works, recordings, and movements, and PunkCore should be regarded as an enrichment to these schemas in that it provides the contextual background for musical works associated with the Punk movement.

### Namespaces used, with prefixes

Dublin Core metadata terms (dc)  
http://dublincore.org/documents/dcmi-terms/

LODE: an ontology for Linking Open Descriptions of Events (lode)  
http://linkedevents.org/ontology/

MODS: Metadata Object Description Schema (mods)  
http://www.loc.gov/mods/

MARC relator terms (marcrel)  
http://id.loc.gov/

FOAF Vocabulary specification (foaf)  
http://xmlns.com/foaf/spec/

Music Ontology (mo)  
http://purl.org/ontology/mo/

### Terms

|   | **Title** |
|------|---|
| **Name of Term**        | dc:title                                  |
| **Term URI**            | http://purl.org/dc/terms/title             |
| **PunkCore Label**      | Title                                      |
| **Defined by**          | http://dublincore.org/documents/dcmi-terms |
| **Source Definition**   | A name given to the resource.              |
| **PunkCore Definition** |                                            |
| **Type of term**        | Element                                    |
| **Refines**             |                                            |
| **Refined by**          | Alternative title                          |
| **Obligation**          | Required                                   |
| **Occurrence**          | Not repeatable                             |


|   | **Alternative Title** |
|------|---|
| **Name of Term**        | dc: title                                  |
| **Term URI**            | http://purl.org/dc/terms/alternative             |
| **PunkCore Label**      | Alternative title                                      |
| **Defined by**          | http://dublincore.org/documents/dcmi-terms |
| **Source Definition**   | An alternative name for the resource.            |
| **PunkCore Definition** |                                            |
| **Type of term**        | Element                                    |
| **Refines**             |    Title                                        |
| **Refined by**          |                           |
| **Obligation**          | Optional                                   |
| **Occurrence**          | Repeatable                             |